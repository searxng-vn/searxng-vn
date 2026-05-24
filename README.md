# The Vietnam SearXNG Community

An independent, privacy-first search engine made by and for the people of **Vietnam**.

## The Mission
[SearXNG Vietnam](https://searxng.io.vn) (`searxng.io.vn`) is a free, public metasearch engine built to return control of the internet back to everyday users.

Most modern search engines track your location, log your private search history, profile your behavior, and serve you targeted ads. Our goal is to provide a clean, localized search experience that aggregates results from across the web without tracking you, profiling you, or compromising your digital identity.

Privacy isn't a luxury for tech experts—it is a fundamental right for every citizen. Because you cannot see our backend servers, our entire operation is built on absolute transparency.

## The Vietnam Fork & Customization
We don't just host the standard code—we are actively maintaining a dedicated fork of the [SearXNG](https://github.com/searxng/searxng) project tailored specifically for the Vietnamese digital landscape:

- **Localized Design:** We are building a custom, lightweight theme designed to feel familiar, modern, and uniquely reflective of Vietnamese culture.
- **Viet-Centric Plugins:** We are developing native plugins to optimize local search queries, handle Vietnamese script nuances better, and improve domestic platform indexing.
- **Uncompromised Core:** While we adapt the interface and localization, we strictly promise never to touch or alter the core privacy-preserving architecture of the original SearXNG project.

## Technical Transparency
For the developers and privacy purists who audit our infrastructure, we adhere strictly to a zero-trust model:

- **Direct End-to-End Encrypted Routing:** [Cloudflare](https://www.cloudflare.com) is utilized strictly for [Anycast DNS](https://www.cloudflare.com/learning/dns/what-is-anycast-dns) resolution ([Grey Cloud / DNS-only](https://developers.cloudflare.com/dns/proxy-status/#dns-only-records)). We completely bypass edge proxies. There is zero SSL termination or packet inspection by third parties; the encrypted connection terminates directly on our origin server.
- **Secure Webserver:** Our gateway enforces strict [TLS 1.3](https://wikipedia.org/wiki/Transport_Layer_Security#TLS_1.3)-only cryptography and an A+ grade [Content Security Policy](https://wikipedia.org/wiki/Content_Security_Policy) (CSP).
- **Automated Dependency Pipeline:** Upstream engine fixes are pulled automatically to guarantee your search results never break when external search APIs change.

## The Strict Zero-Log Policy
We cannot leak data that we do not have. Our infrastructure operates under a hard data-void protocol:
- **No Telemetry:** We run zero tracking scripts, cookie compliance popups, or user analytics.
- **No Disk Logging:** Both our web gateway and containerized search application are explicitly configured to drop all access logs. Your IP address, search queries, and device metadata are never saved, stored, or written to disk.

## Community & Support
If you want to contribute to the theme, suggest a plugin, or report a broken engine, join the project:

- **Email:** [searxng-vn@proton.me](mailto:searxng-vn@proton.me)
- **Matrix Chat:** [@searxng-vn:matrix.org](https://matrix.to/#/@searxng-vn:matrix.org)

*Maintained with integrity for the public good, operating in strict compliance with the global [searx.space](https://searx.space) network rules.*