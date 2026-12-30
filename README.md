# Residential Proxies
[![residential-proxies](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/47-residential-Proxies.png)](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=residential-proxies&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=residential-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=residential-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=residential-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What are Residential Proxies?](#what-are-residential-proxies)
    + [How the Proxy Pool Works](#how-the-proxy-pool-works)
    + [Core Features](#core-features)
    + [Advanced Filtering Features](#advanced-filtering-features)
- [How Residential Proxies Work](#how-residential-proxies-work)
    + [Basic Setup Flow](#basic-setup-flow)
    + [Proxy List and Port Mapping](#proxy-list-and-port-mapping)
    + [Available Protocols](#available-protocols)
    + [Authentication](#authentication)
- [Residential Proxies vs Other Proxy Types](#residential-proxies-vs-other-proxy-types)
- [When to Use Residential Proxies](#when-to-use-residential-proxies)
- [Fair Usage Policy](#fair-usage-policy)
- [Learn More](#learn-more)
- [Contact Us](#contact-us)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)

Welcome to the official repository overview for Oxylabs' [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877) This guide provides a technical overview of how our residential proxies work, their core features, and how to implement advanced filtering to optimize your web scraping infrastructure.

## What are Residential Proxies?

Residential proxies route your internet traffic through an intermediary server that uses an IP address provided by an Internet Service Provider (ISP) to a real, physical device (such as a desktop computer or a mobile phone).

Residential IPs belong to legitimate users. This makes them highly trusted by target servers, allowing developers to extract public data without triggering CAPTCHAs or IP blocks.


### How the Proxy Pool Works

When your scraper sends a request through our network, it connects to a central Oxylabs gateway. The gateway then automatically assigns an available IP address from our continuously updated global pool of real devices.
Developers can configure the gateway to:
- **Rotate IPs:** Assign a new IP address for every single concurrent request.
- **Maintain Sticky Sessions:** Keep the same IP address for a specified duration (up to 24 hours), which is essential for navigating multi-step forms or complex login flows.

### Core Features

To provide the best residential proxies for enterprise-level data extraction, our infrastructure is built around these technical pillars:

- **Vast proxy pool:** Access millions of ethically sourced, real-device IPs worldwide
- **Precise geo-targeting:** Filter requests down to the country, state, city, or specific ASN level
- **Multiple country selection:** Target up to 20 countries from one request by listing them in the username, instead of running a separate request per market
- **Flexible session control:** Choose between per-request IP rotation or sticky sessions (up to 24 hours)
- **Lookalike sessions:** When an exit node goes offline, continue on an IP matched to the previous one — same city, ISP and device platform — instead of an unrelated address
- **Advanced fingerprint filtering:** Specify operating systems (Windows, macOS, Android, etc.)
- **IP version selection:** Choose between IPv4/IPv6 to match target requirements
- **Unlimited concurrent sessions:** Scale your scraping operations without artificial connection limits
- **Stable gateway and port model:** Connect via a single endpoint `pr.oxylabs.io` without managing individual IP lists
- **Multi-protocol support:** `HTTP`, `HTTPS`, and `SOCKS5`
- **Flexible authentication:** Credentials (username/password) or IP whitelisting
- **Centralized management:** Track usage, manage sub-users, and configure limits via the Oxylabs dashboard
- **Session control:** Supports sticky sessions for workflows where IP consistency matters

### Advanced Filtering Features

To maximize success rates on strictly protected targets, Oxylabs allows developers to pass specific parameters to the proxy gateway.

#### 1. IP Version (IPv4 / IPv6)

Depending on your target server's supported protocols, you can filter the proxy pool to route requests exclusively through IPv4 or IPv6 addresses.
Read more in our [IP version documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/advanced-filters/ip-version?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).

#### 2. Platform (OS) Selection

You can specify the operating system of the proxy peer. Supported platforms include: Android, iOS, Windows, macOS, Linux.
Why this matters: Matching the proxy's OS with your scraper's TCP and HTTP/browser fingerprints is crucial for managing advanced automated request systems. Aligning the OS selection with your scraper's fingerprint significantly improves success rates.

Read more in the [Platform (OS) documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/advanced-filters/platform-os?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).

#### 3. Multiple Country Selection

Rather than setting up a separate request for each market, you can list up to 20 countries in the `cc` parameter and let one rotating request set cover all of them:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD" \
  https://ip.oxylabs.io/location
```

Country codes are ISO 3166-1 alpha-2 and case-insensitive. Exit nodes are distributed in proportion to the
pool size of each country, so a country with more available IPs serves a larger share of the requests. If one
of the listed countries has no IPs available, the remaining countries cover the request; if none are
available, the request returns a 502.

A country list replaces the other location parameters rather than combining with them — city, state,
continent, ZIP code, geohash, ASN and coordinates do not apply while `cc` carries more than one country.

Read more in the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).

## How Residential Proxies Work

Residential Proxies use a backconnect gateway instead of a static IP list. Each request is routed through the Oxylabs gateway and matched to an available residential peer based on the parameters you provide.

### Basic Setup Flow

1. **Purchase a proxy plan.** Access the global residential IP pool directly from the dashboard.
2. **Create proxy credentials.** Generate a username and password in the [Oxylabs dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).
3. **Send a test request.** Route traffic through the gateway and the rotating port:

```bash
curl -x http://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location
```

The sample request above consists of:

- **Host:** `pr.oxylabs.io`
- **Port:** `7777` for rotating IPs on every request
- **Credentials:** `customer-USERNAME:PASSWORD` where the `customer-` prefix is mandatory
- **Request target:** `https://ip.oxylabs.io/location`

If the request is successful, the response will display a random residential IP address from the global pool. Since port `7777` is used for rotation, a new IP address will be assigned for every subsequent request. To maintain the same IP for up to 24 hours (sticky session), ports can be changed to the `10000-100000` range (e.g., `10001`, `10002`, etc.).


### Proxy List and Port Mapping

Residential proxy connection details can be directly accessed in the Oxylabs dashboard. Since residential proxies utilize a backconnect gateway rather than a static list of IPs, the connection parameters consist of:

| Column | Description |
|--------|-------------|
| Entry point | The backconnect gateway used to access the proxy pool, for example `pr.oxylabs.io` |
| Port | The port that defines the session behavior |
| Country | The geographic location targeted dynamically by appending parameters to the username |
| ISP (ASN) | The specific provider or ASN targeted dynamically by appending parameters to the username |
| Assigned IP | A dynamic residential IP assigned from the global pool upon a successful connection |

Users can also manage sub-users, track traffic usage, and generate proxy endpoints programmatically via the RESTful API. For more details, refer to the official [Residential Proxies documentation](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).

### Available Protocols

Residential Proxies support the following protocols:

| Protocol | Request example |
|----------|-----------------|
| HTTP | `curl -x http://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |
| HTTPS | `curl -x https://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |
| HTTP/3 (MASQUE)* | `masque.oxylabs.io:50000` [implementations](https://github.com/oxylabs/masque-http3-go-example) are required to run the requests, the MASQUE service runs over QUIC on a dedicated UDP Port|
| SOCKS5 (`TCP` and `UDP`) | `curl -x socks5h://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |

**Note:** Make sure that the libraries or third-party tools you use are compatible with `HTTPS` and `SOCKS5`.

*Google is a restricted target to use with UDP connection.*


### Authentication

Residential Proxies support two primary authentication methods:

- **Username and password** pPass your credentials directly within your request headers or proxy URL string (e.g., `customer-username:password@pr.oxylabs.io:7777`).
- **IP whitelisting** Add your server's public IP address to your Oxylabs dashboard. Once whitelisted, any requests originating from that IP will be automatically authenticated without needing a username and password.

## Residential Proxies vs Other Proxy Types

Understanding the difference between proxy types is crucial for optimizing your scraping pipeline's cost and success rate. Here is how the best residential proxies compare to other solutions:

| Feature | Residential Proxies | Datacenter Proxies | ISP Proxies |
|---------|----------------------|--------------------|-------------|
| Source | Real user devices (mobile and desktop) | Cloud server data centers | ISP-assigned server IPs |
| IP rotation | Highly dynamic, with per-request or sticky sessions | Static or limited rotation | Static or limited rotation |
| Trust score | Very high | Low to medium | High |
| Speed | Variable, depending on peer connection | Extremely fast | Very fast |
| Best use case | Managing strict automated request systems and localized scraping | High-speed bulk scraping on unprotected sites | Long sessions and account management workflows |

## When to Use Residential Proxies

Residential Proxies are best suited for:

- **Public data collection:** Scrape highly protected targets, such as flight aggregators or real estate listings, without being blocked.
- **Ad verification:** Check localized ad placements, ensure compliance, and detect fraud by viewing pages exactly as a real user in that specific region would.
- **Market research and e-commerce:** Gather accurate, localized pricing, product availability, and customer reviews from global markets to inform competitive pricing models.

## Fair Usage Policy

To maintain network quality for all users, the service operates under a Fair Usage Policy:

- **Bandwidth-based billing:** Strictly measured by the amount of data transferred (GB).
- **Unlimited concurrent sessions:** No limits on your concurrent connections.
- **Ethical usage requirements:** All proxies must be used in accordance with Oxylabs Acceptable Use Policy. Illegal activities, credential stuffing, or DDoS attacks are strictly prohibited and will result in immediate termination.

## Practical use cases

| Use case | What the proxies do for it |
| --- | --- |
| Large-scale public data collection | A new IP per request by default, so one address is never the bottleneck |
| Price and catalogue monitoring | City- and ZIP-level targeting, where prices differ by location |
| Ad verification and brand protection | Traffic that reads as an ordinary visitor in the market you choose |
| SERP and marketplace research | Enough pool breadth that a long run does not exhaust the addresses |
| Multi-step flows and logins | Sticky sessions through `sessid`, extended with `sesstime` when a flow runs long |
| Multi-profile browsers and account workflows | Lookalike sessions through `sessid_similar_ip`, so a lost exit node is replaced by a matching IP rather than a random one |
| Travel fare and availability checks | Coordinate and ASN targeting for results that depend on where you appear to be |
| Multi-market monitoring | Up to 20 countries listed in one username, so a single run covers every market instead of one run each |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Transparent pricing:** see [pricing](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877) for the current per-GB and per-IP rates.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How long does a sticky session last?

A session held with `sessid` lasts ten minutes by default and can be extended with `sesstime`, up to
24 hours. Without a `sessid` the IP changes with every request.

### Can I guarantee the same exit node for a whole session?

`sessid_oneip` binds a session strictly to one exit node; if that node drops, the request fails with
a 502 rather than quietly moving to another IP.

### What happens when the exit node goes offline mid-session?

With `sessid`, the session continues on whatever IP is free next. `sessid_similar_ip` instead moves it
to an IP that matches the previous one on city, ISP and device platform, keeping the same session ID
and expiry time. If no match is available, the request fails with a 502 rather than switching to an
unrelated address. The change is gradual rather than random, which matters for multi-profile browsers,
social media and e-commerce workflows that need session consistency. Location parameters (`cc`, `st`,
`city`) apply to the first IP of the session.

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-US-city-los_angeles-sessid_similar_ip-abc123-sesstime-30:PASSWORD" \
  https://ip.oxylabs.io/location
```

See the [session control documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877).

### How precisely can I target a location?

Country, city, US state, continent, US ZIP code, ASN and geohash, as listed in the parameter table
above. City targeting requires a country alongside it.

### Can one request cover several countries?

Yes. `cc` accepts up to 20 comma-separated ISO 3166-1 alpha-2 country codes, so a single rotating request
set can draw exit nodes from all of them instead of needing one request per country:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD" \
  https://ip.oxylabs.io/location
```

IPs are spread across the listed countries in proportion to how many are available in each. The other
location parameters do not apply alongside a country list.

### Which protocols are supported?

HTTP, HTTPS, HTTP/3 (MASQUE) and SOCKS5.

### Where are these IPs from?

They are provided by Internet Service Providers and sourced from informed, consenting participants.
Oxylabs is a founding member of the Ethical Web Data Collection Initiative.

## Learn More

For detailed configuration, advanced usage, and multi-language code examples, check these official pages:

- [Get started with Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877)
- [Residential Proxies documentation](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877)
- [Third-party integration guide](https://developers.oxylabs.io/proxies/integration-guides/3rd-party-integrations?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877)

## Contact Us

If you have questions or need support, reach out to us at support@oxylabs.io, or through live chat, accessible via [Oxylabs Dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=residential-proxies&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). For enterprise-related inquiries, contact your dedicated account manager.
