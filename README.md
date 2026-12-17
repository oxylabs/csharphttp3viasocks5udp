# HTTP/3 via SOCKS5 UDP — C# (.NET 8) Example

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/148-to-150-http3-via-SOCKS5-UDP.png)](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

Performs an HTTP/3 request through a SOCKS5 **UDP** proxy.

- [Why HTTP/3 needs SOCKS5 UDP](#why-http3-needs-socks5-udp)
- [Prerequisites](#prerequisites)
- [Build](#build)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Files](#files)
- [Caveats](#caveats)
- [Security](#security)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## Why HTTP/3 needs SOCKS5 UDP

HTTP/3 does not run on TCP. It runs on QUIC, which is carried in UDP datagrams, so every ordinary proxying route fails: an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a byte stream, and a client asked to use one simply falls back to HTTP/1.1 or HTTP/2.

SOCKS5 can carry UDP, through the `UDP ASSOCIATE` command in RFC 1928 §7. The client opens a TCP control connection to the proxy, authenticates (RFC 1929 if the proxy requires it), and asks for an association; the proxy answers with the address of a UDP relay. From then on each datagram is sent to that relay with a short SOCKS5 header naming the real target, and replies come back with the same header to strip. Closing the control connection ends the association.

Few HTTP client libraries expose any of this, which is why the sample wires it by hand: a local UDP shim does the header wrapping, the HTTP/3 stack is pointed at that shim, and TLS SNI and the HTTP `:authority` are kept set to the real target so the origin sees a normal request.

The Oxylabs entry point for SOCKS UDP is `socks.pr.oxylabs.io:7777`; the [protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877) covers it alongside MASQUE, the native HTTP/3 route.

## What this sample does

HTTP/3 runs on UDP (QUIC), which requires the proxy to support SOCKS5 `UDP ASSOCIATE` (RFC 1928 §7) — a feature most HTTP client libraries do not expose. This sample bridges the gap by:

- Negotiating SOCKS5 `UDP ASSOCIATE` (with optional user/password auth, RFC 1929).
- Running an in-process loopback UDP shim that re-frames every QUIC datagram with the SOCKS5 UDP header and forwards it to the proxy's UDP relay (and vice versa).
- Pointing the .NET `HttpClient` HTTP/3 stack at the loopback shim while keeping TLS SNI and the HTTP `:authority` set to the real target.

## Prerequisites

- .NET 8 SDK
- `MsQuic` runtime (required for HTTP/3 in `HttpClient`):
  - **Windows / Linux:** shipped with the .NET 8 runtime — no action needed in most cases.
  - **macOS:** `brew install msquic`

## Build

```bash
dotnet build -c Release
```

This produces `bin/Release/net8.0/http3viasocks5udp` (or `.exe` on Windows).

For a self-contained binary:

```bash
dotnet publish -c Release -r osx-arm64 --self-contained -p:PublishSingleFile=true
# or: linux-x64, win-x64, osx-x64
```

## Usage

```
  -body string
        optional request body
  -h string
        proxy host with port, i.e. host:port (default "socks.pr.oxylabs.io:7777")
  -p string
        proxy password
  -t string
        target host (default "echo-udp.oxylabs.io")
  -u string
        proxy username
```

For example:

```bash
dotnet run -- -h socks.pr.oxylabs.io:7777 -u myproxyusername -p myproxypassword -t echo-udp.oxylabs.io -body "Hello HTTP3"
```

Or the built binary:

```bash
./bin/Release/net8.0/http3viasocks5udp \
  -h socks.pr.oxylabs.io:7777 \
  -u myproxyusername \
  -p myproxypassword \
  -t echo-udp.oxylabs.io \
  -body "Hello HTTP3"
```

## How it works

```
+---------------------+   QUIC over UDP   +-----------------------+   SOCKS5 UDP    +-------------+
| HttpClient HTTP/3   | <---------------> | Loopback shim         | <-------------> | SOCKS5 UDP  |
| (MsQuic, dial       |  127.0.0.1:NNNN   | (Socks5UdpRelay)      |  BND.ADDR:PORT  | relay       |
|  127.0.0.1:NNNN)    |                   | wraps/unwraps SOCKS5  |                 |             |
+---------------------+                   +-----------------------+                 +-------------+
                                                                                            |
                                                                                            v
                                                                                  +-------------------+
                                                                                  | echo-udp.oxylabs  |
                                                                                  | .io:443 (HTTP/3)  |
                                                                                  +-------------------+

(separate TCP control connection to the SOCKS5 proxy is held open the whole time)
```

Key tricks:

- `Socks5UdpClient` opens the **TCP** control connection, runs the greeting + optional `USER/PASS` auth, then issues `UDP ASSOCIATE`. The control connection is kept open for the lifetime of the request — closing it tells the proxy to tear down the UDP relay.
- `Socks5UdpRelay` binds a UDP socket on `127.0.0.1`, plus a second UDP socket connected to the proxy's relay endpoint. Two `Task` pumps run concurrently:
  - **client → relay:** prepend the RFC 1928 §7 header (`ATYP=DOMAINNAME`, the real target host + port) to each datagram from `HttpClient`/MsQuic.
  - **relay → client:** strip the header off each reply and forward the QUIC payload back to MsQuic's source port.
- `Http3Socks5Runner` issues the request to `https://127.0.0.1:<localPort>/` so MsQuic dials the loopback shim, but pre-sets `SocketsHttpHandler.SslOptions.TargetHost = "<real target>"` so the TLS SNI still advertises the real hostname, and overrides `request.Headers.Host` so the origin sees the real `:authority`. `RemoteCertificateValidationCallback` returns `true` (mirroring the Go example's `InsecureSkipVerify`).

## Files

| File | Purpose |
| --- | --- |
| [`Program.cs`](Program.cs) | CLI flag parsing and lifecycle orchestration. |
| [`Socks5UdpClient.cs`](Socks5UdpClient.cs) | SOCKS5 greeting, RFC 1929 auth, and `UDP ASSOCIATE`. |
| [`Socks5UdpRelay.cs`](Socks5UdpRelay.cs) | Loopback UDP shim with SOCKS5 header wrap/unwrap. |
| [`Http3Socks5Runner.cs`](Http3Socks5Runner.cs) | `HttpClient` HTTP/3 wiring with SNI + cert overrides. |

## Caveats

- **UDP target only:** the SOCKS5 `UDP ASSOCIATE` association only forwards UDP datagrams. The target must speak HTTP/3 (i.e. UDP/443). It cannot be used to proxy HTTP/1.1 or HTTP/2 traffic.
- **One request per association:** this sample opens a fresh SOCKS5 association per invocation. For a long-running client you can reuse the `Socks5UdpClient` + `Socks5UdpRelay` and make multiple requests through the same `HttpClient`.

## Security

This sample sets `RemoteCertificateValidationCallback => true`, which **disables TLS certificate validation**. It exists purely to keep the demo runnable against arbitrary endpoints — **do not copy this into production code**. For real use, replace the callback with one that validates the chain against a real trust store and pins/checks the SAN against `SslOptions.TargetHost`.

## Practical use cases

| Use case | What the sample shows |
| --- | --- |
| Confirming HTTP/3 through a proxy | One request to `echo-udp.oxylabs.io`, and the response |
| Negotiating the association | `Socks5UdpClient` — greeting, RFC 1929 auth and `UDP ASSOCIATE` |
| Bridging to MsQuic | `Socks5UdpRelay`, a loopback shim wrapping each QUIC datagram |
| Keeping SNI correct | `SslOptions.TargetHost` and the `Host` header set to the real target |
| Publishing a binary | `dotnet publish` with a runtime identifier, self-contained |
| Reusing the code | The four files listed above, each with one responsibility |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to build it?

The .NET 8 SDK, and the MsQuic runtime that `HttpClient` uses for HTTP/3 — bundled with the .NET 8 runtime on Windows and Linux, installed separately on macOS.

### Why can't I use a normal HTTP proxy for HTTP/3?

Because an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a TCP stream, and QUIC needs UDP datagrams. A client offered only a TCP tunnel downgrades to HTTP/1.1 or HTTP/2.

### Which entry point handles UDP?

`socks.pr.oxylabs.io:7777`, the dedicated SOCKS UDP entry point. SOCKS TCP for ordinary web requests is `socks5h://pr.oxylabs.io:7777`.

### Is there an alternative to SOCKS5 for HTTP/3?

Yes — MASQUE, which tunnels UDP over HTTP/3 natively at `masque.oxylabs.io:50000` and is the recommended route for HTTP/3 requests. [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) shows it in Go.

### Are there restricted targets?

Google is a restricted target over UDP connections. The [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877) lists the current restrictions.

### Can I select a country?

Not with a country-specific entry point — SOCKS5 does not support them. Use username-based location parameters such as `customer-USERNAME-cc-FR`.

## Learn more

- [gohttp3viaSOCKS5UDP](https://github.com/oxylabs/gohttp3viasocks5udp) and [javahttp3viaSOCKS5UDP](https://github.com/oxylabs/javahttp3viasocks5udp) — the same example in Go and Java
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877) — the pool behind the entry point
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877) — SOCKS5 over TCP and UDP, and MASQUE
- [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) — the native HTTP/3 route
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=csharphttp3viasocks5udp&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
