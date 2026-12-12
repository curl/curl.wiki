# DNS over HTTPS (DoH)

DoH queries resolve over HTTPS for privacy, performance, and security. DoH also makes it easier to use a name server of your choice instead of the one configured for your system.

- [RFC 8484 - DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/info/rfc8484/)

# Publicly available servers

| Name | DOH URL | No Logging? | No Filter? | DNSSEC? | Comment |
|---|---|---|---|---|---|
| [4netguides](https://4netguides.org) | https://ns2.4netguides.org/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot |
| [a47.me](https://dns.a47.me/dns-query) | https://dns.a47.me/dns-query | :x: | :x: | :heavy_check_mark: | |
| [adfilter](https://adfilter.net/) | perth: https://per.adfilter.net/dns-query<br>adelaide: https://adl.adfilter.net/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, aggregated statistics kept for 30 days. also support dot |
| [adfreedns](https://adfreedns.top/dns-query) | https://adfreedns.top/dns-query | :x: | :x: | :heavy_check_mark: | adblocking. also support dot & doq |
| [adguard uncensored](https://adguard-dns.io/en/public-dns.html) | https://unfiltered.adguard-dns.com/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | dnssec enabled and tls 1.3. also support dot & doq |
| [adguard](https://adguard-dns.io/en/public-dns.html) | default: https://dns.adguard-dns.com/dns-query <br> family protection: https://family.adguard-dns.com/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | default provides ad-blocking at dns level, while family protection adds adult site blocking. dnssec enabled and tls 1.3. also support dot & doq |
| [alekberg](https://dnsnl.alekberg.net/dns-query) | https://dnsnl.alekberg.net/dns-query | :x: | :x: | :heavy_check_mark: | |
| [alidns](https://alidns.com) | https://dns.alidns.com/dns-query | :x: | :x: | :heavy_check_mark: | also support dot & doq |
| [andrews & arnold](https://aa.net.uk/dns) | https://dns.aa.net.uk/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no logging (see [dns disclaimer](https://www.aa.net.uk/legal/dohdot-disclaimer/)), also support dot |
| [angry.im](https://angry.im) | https://doh.angry.im/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, opennic |
| [anon.no](https://dns.anon.no/dns-query) | https://dns.anon.no/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use adguard browsing security web service, also support dot & doq |
| [applewebkit.dev](https://dns.applewebkit.dev/dns-query) | https://dns.applewebkit.dev/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, also support dot |
| [aquilenet dns](https://dns.aquilenet.fr/) | https://dns.aquilenet.fr/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | non profit isp diy in france. support ipv4+ipv6, dot, uncensored, unfiltered, encrypted, dnssec |
| [arnor.org](https://arnor.org) | https://nsec.arnor.org/dns-query | :x: | :x: | :heavy_check_mark: | block ads, malware, phishing. support dot, doq & doh3. only logs filtered urls. redirects some urls for privacy. dnssec is enforced. (see [dns disclaimer](https://arnor.org/nsec_disclaimer.txt)) |
| [asteri moon](https://dns.asterimoon.com/dns-query) | https://dns.asterimoon.com/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, also support dot |
| [bazooki-infra.dev](https://bazooki-infra.dev/dns-query) | https://bazooki-infra.dev/dns-query | :x: | :x: | :heavy_check_mark: | |
| [beatquantum](https://beatquantum.com/stamps) | https://beatquantum.com/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no logging, unfiltered, dnssec validated, uk. also support doh3, dot & doq. classical, hybrid (x25519mlkem768) and pure ml-kem key exchange |
| [belnet](https://dns.belnet.be) |https://dns.belnet.be/dns-query | :x: | :x: | :heavy_check_mark: | |
| [ben hocking](https://bmwhocking.com) |https://dns.bmwhocking.com/dns-query | :x: | :x: | :heavy_check_mark: | |
| [bezmezhau](https://bezmezhau.com/setup) | https://dns.bezmezhau.com/dns-query | :x: | :x: | :heavy_check_mark: | |
| [bitservices](https://www.bitservices.io/) | https://dns.bitservices.io/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, use cloudflare upstream, also support dot & doq |
| [blue shield umbrella](https://blue-shield.at) | https://rfree1.blue-shield.at/dns-query<br>https://rfree2.blue-shield.at/dns-query | :x: | :x: | :heavy_check_mark: | also support dot |
| [brembeck.cloud](https://dns.brembeck.cloud/dns-query) | https://dns.brembeck.cloud/dns-query | :x: | :x: | :heavy_check_mark: | block ads & porn, use adguard browsing security and parental control web service |
| [busold.ws](https://busold.ws) | https://dns.busold.ws/dns-query | :x: | :x: | :heavy_check_mark: | block ads, also support dot |
| [canarypwn](https://aaaab3n.moe/networks) | https://doh.aaaab3n.moe/dns-query-114514 | :x: | :x: | :heavy_check_mark: | use cloudflare upstream |
| [caspervk.net](https://dns.caspervk.net/dns-query) | https://dns.caspervk.net/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot |
| [cert estonia](https://www.ria.ee/en/news/application-developed-cert-ee-protects-against-phishing-and-malware) | https://dns.cert.ee/dns-query | :x: | :x: | :heavy_check_mark: | block phishing, malware, porn & gambling, support dot |
| [chenu.ch](https://chenu.ch/) | https://dns.chenu.ch/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, support dot |
| [christer warén](https://christerwaren.fi) | https://dns.christerwaren.fi | :x: | :x: | :heavy_check_mark: | support dot |
| [chunghwamc](https://chunghwamc.com) | https://dns.chunghwamc.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot & doq |
| [cira canadian shield](https://www.cira.ca/en/canadian-shield/configure/summary-cira-canadian-shield-dns-resolver-addresses/) family | https://family.canadianshield.cira.ca/dns-query | :x: | :x: | :heavy_check_mark: | supports dnssec, dot, keeps dns traffic inside canada. <br> includes protected and private features and blocks pornographic content. |
| [cira canadian shield](https://www.cira.ca/en/canadian-shield/configure/summary-cira-canadian-shield-dns-resolver-addresses/) private | https://private.canadianshield.cira.ca/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | supports dnssec, dot, keeps dns traffic inside canada. <br> dns resolution service that keeps your dns data private from third-parties. |
| [cira canadian shield](https://www.cira.ca/en/canadian-shield/configure/summary-cira-canadian-shield-dns-resolver-addresses/) protected | https://protected.canadianshield.cira.ca/dns-query | :x: | :x: | :heavy_check_mark: | supports dnssec, dot, keeps dns traffic inside canada. <br> includes private features and adds malware and phishing blocking. |
| [cisco umbrella (opendns)](https://support.opendns.com/hc/en-us/articles/360038086532-using-dns-over-https-doh-with-opendns) | standard: https://doh.opendns.com/dns-query <br> familyshield (blocks adult content):  https://doh.familyshield.opendns.com/dns-query <br> umbrella: https://doh.umbrella.com/dns-query | :x: | :x: | :heavy_check_mark: | dnssec, anycast |
| [cleanbrowsing](https://cleanbrowsing.org/help/docs/dnsoverhttps/) | https://doh.cleanbrowsing.org/doh/family-filter/ <br><br> filter that allows some mixed-content sites: https://doh.cleanbrowsing.org/doh/adult-filter/ <br><br> malware blocking only: https://doh.cleanbrowsing.org/doh/security-filter/ | :x: | :x: | :heavy_check_mark: | anycast doh server with parental control (restricts access to adult content + enforces safe search), support dot |
| [cleveradmin](https://www.cleveradmin.de/public-adguard-dns-resolver/) | https://dns1.techniverse.net/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, also support dot & doq |
| [cloudflare](https://developers.cloudflare.com/1.1.1.1/) | https://cloudflare-dns.com/dns-query <br><br> mozilla: https://mozilla.cloudflare-dns.com/dns-query <br><br> block malware: https://security.cloudflare-dns.com/dns-query <br><br> block malware and adult content: https://family.cloudflare-dns.com/dns-query <br><br> dns64: https://dns64.cloudflare-dns.com/dns-query | :x: | :x: | :heavy_check_mark: | supports both -04 and -13 content-types, also support [dot](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-tls/) |
| [control d](https://controld.com/free-dns) unfiltered | https://freedns.controld.com/p0 | :x: | :heavy_check_mark: | :heavy_check_mark: | controld is a fully customizable anycast dns service, support dot & doq |
| [control d](https://controld.com/free-dns) | malware (block malware): <br> https://freedns.controld.com/p1 <br> ads & tracking (block malware + ads & tracking): <br> https://freedns.controld.com/p2 <br> social (block malware + ads & tracking + social networks): <br> https://freedns.controld.com/p3 <br> family friendly (block malware + ads & tracking + adult content + drugs): <br> https://freedns.controld.com/family <br> uncensored (unblock censored domains from various countries) <br> https://freedns.controld.com/uncensored <br><br> - 3rd party filters - <br><br> oisd - full: <br> https://freedns.controld.com/x-oisd <br> oisd - basic: <br> https://freedns.controld.com/x-oisd-basic <br> stevenblack unified: <br> https://freedns.controld.com/x-stevenblack <br> dev dan's hosts: <br> https://freedns.controld.com/x-devdan <br> 1hosts - mini: <br> https://freedns.controld.com/x-1hosts-mini <br> 1hosts - lite: <br> https://freedns.controld.com/x-1hosts-lite <br> 1hosts - pro: <br> https://freedns.controld.com/x-1hosts-pro <br> hagezi's dns - light <br> https://freedns.controld.com/x-hagezi-light <br> hagezi's dns - normal: <br> https://freedns.controld.com/x-hagezi-normal <br> hagezi's dns - pro: <br> https://freedns.controld.com/x-hagezi-pro <br> hagezi's dns - pro plus: <br> https://freedns.controld.com/x-hagezi-proplus <br> hagezi's dns - ultimate: <br> https://freedns.controld.com/x-hagezi-ultimate <br> hagezi's dns - tif (threat intelligence feeds) <br> https://freedns.controld.com/x-hagezi-tif <br> goodbyeads: <br> https://freedns.controld.com/x-goodbyeads <br> adguard filter: <br> https://freedns.controld.com/x-adguard <br> | :x: | :x: | :heavy_check_mark: | controld is a fully customizable anycast dns service that allows you to not only block annoyances like malware, tracking, ads, iot telemetry, and more but also unblock over 180 services through a network of proxies in over 100 cities, support dot & doq |
| [conversoempire](https://dns.conversoempire.tech/) | https://dns.conversoempire.tech/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | converso public dns is presented as an encrypted, zero-log resolver with filtering built in. |
| [cooldns](https://cooldns.one/) usa | https://us.dns.cooldns.one/dns-query | :x: | :x: | :heavy_check_mark: | they filter ads, trackers and known malicious domains using the hagezi lists. we do not offer doh3 or doq. it does not block youtube ads and is not a vpn. |
| [cooldns](https://cooldns.one/) | https://dns.cooldns.one/dns-query | :x: | :x: | :heavy_check_mark: | they filter ads, trackers and known malicious domains using the hagezi lists. we do not offer doh3 or doq. it does not block youtube ads and is not a vpn. |
| [cynthialabs](https://cynthialabs.net/dns/) | https://dns.cynthialabs.net/dns-query | :x: | :x: | :heavy_check_mark: | adblocking |
| [cz.nic](https://www.nic.cz/odvr/) | https://odvr.nic.cz/dns-query | :x: | :x: | :heavy_check_mark: | runs on [knot resolver](https://www.knot-resolver.cz/) (`doh2`), supports dnssec, provided by `.cz` tld operator, support dot |
| [d94.xyz](https://dns.d94.xyz/dns-query) | https://dns.d94.xyz/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [datenquark.de](https://dns.datenquark.de/dns-query) | https://dns.datenquark.de/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot |
| [dev-umbrellagov](https://dns.dev-umbrellagov.com/dns-query) | https://dns.dev-umbrellagov.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [digitale gesellschaft](https://www.digitale-gesellschaft.ch/dns/) | https://dns.digitale-gesellschaft.ch/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no query/ip logging, no filtering, qname minimization, tls 1.3, dnssec, dot; https://www.digitale-gesellschaft.ch/dns/ |
| [disconnect.app](https://doh.disconnect.app/dns-query) | https://doh.disconnect.app/dns-query | :x: | :x: | :heavy_check_mark: | use cloudflare upstream |
| [dns over tor](https://www.dnsovertor.cc/?lang=en) |https://japan.dnsovertor.cc/dns-query<br>https://chuncheon.dnsovertor.cc/dns-query<br>https://seoul.dnsovertor.cc/dns-query | :x: | :x: | :heavy_check_mark: | |
| [dns.digitalsize.net](https://dns.digitalsize.net/) | https://dns.digitalsize.net/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | a public, non-tracking, non-filtering dns resolver with dnssec enabled, qname minimization and no edns client subnet. supports dot. hosted in germany. |
| [dns.sb](https://dns.sb/doh/) | https://doh.dns.sb/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | dnssec & qname minimization enabled, no logging, also [support dot](https://dns.sb/dot/) |
| [dns4all](https://dns4all.eu/) | https://doh.dns4all.eu/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | non-logging, support dot & doq |
| [dns4eu](https://www.joindns4.eu/for-public#resolver-options) unfiltered | https://unfiltered.joindns4.eu/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | co-funded by eu, run by consortium of companies in eu, anonymized and aggregated logging. |
| [dns4eu](https://www.joindns4.eu/for-public#resolver-options) | protective: https://protective.joindns4.eu/dns-query<br>protective and childsafe: https://child.joindns4.eu/dns-query<br>protective and adblocking: https://noads.joindns4.eu/dns-query<br>protective, adblocking, and childsafe: https://child-noads.joindns4.eu/dns-query | :x: | :x: | :heavy_check_mark: | co-funded by eu, run by consortium of companies in eu, anonymized and aggregated logging. |
| [dns4me](https://dns4me.net) | https://ca01.dns4me.net<br>https://ca02.dns4me.net<br>https://us01.dns4me.net<br>https://us02.dns4me.net<br>https://sg01.dns4me.net<br>https://sa01.dns4me.net<br>https://au01.dns4me.net<br>https://uk01.dns4me.net<br>https://nz01.dns4me.net<br>https://ie01.dns4me.net<br>https://de01.dns4me.net | :x: | :x: | :heavy_check_mark: | also support dot |
| [dnsdoh](https://dnsdoh.art/) | https://dnsdoh.art/dns-query | :x: | :x: | :heavy_check_mark: | a public resolver on 194.180.189.33. it filters ads, trackers, malware and phishing with four public blocklists, and answers over four encrypted transports. |
| [dnsforge.de](https://dnsforge.de/) | adblocking : https://dnsforge.de/dns-query <br> ads and pornblocking : https://clean.dnsforge.de/dns-query <br> hard : https://hard.dnsforge.de/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | no logging. support dnssec. hosted in germany, support dot & doq |
| [dnsguard](https://dnsguard.pub/) | https://dns.dnsguard.pub/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, support dot |
| [dnshome.de](https://www.dnshome.de/doh-dot-public-resolver.php) | https://dns.dnshome.de/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | supports doh/doh3 dot/doq and dnscrypt, no logging, no blocking |
| [dnslow.me](https://dnslow.me/) | https://dnslow.me/dns-query | :x: | :x: | :heavy_check_mark: | a protective dns that blocks ads, malware, trackers, phishing and newly registered domains. randomly forward requests to different upstreams for enhanced privacy. support dot |
| [dnspod](https://docs.dnspod.cn/public-dns/dot-doh/) | https://dns.pub/dns-query | :x: | :x: | :heavy_check_mark: | operated by tencent cloud, support dot |
| [doh.beauty](https://doh.beauty) | https://doh.beauty | :x: | :x: | :heavy_check_mark: | |
| [doh.best](https://doh.best/dns-query) | https://doh.best/dns-query | :x: | :x: | :heavy_check_mark: | |
| [doh.buzz](https://doh.buzz/dns-query) | https://doh.buzz/dns-query | :x: | :x: | :heavy_check_mark: | |
| [doh.haus](https://doh.haus/dns-query) | https://doh.haus/dns-query | :x: | :x: | :heavy_check_mark: | |
| [doh.lv](https://doh.lv/dns-query) | https://doh.lv/dns-query | :x: | :x: | :heavy_check_mark: | |
| [domreg.lt](https://domreg.lt) | https://doh.domreg.lt/dns-query | :x: | :x: | :heavy_check_mark: | block porn & gambling, support dot |
| [dremaxx](https://dremaxx.de/en/dns-resolvers) no-adult | https://family.dns.dremaxx.com/dns-query | :x: | :x: | :heavy_check_mark: | adult content blocking |
| [dremaxx](https://dremaxx.de/en/dns-resolvers) | https://open.dns.dremaxx.com/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | non-filtering |
| [dshubham.xyz](https://agh.dshubham.xyz/dns-query) | https://agh.dshubham.xyz/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot & doq |
| [dukun.de](https://dukun.de/) | https://dukun.de/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [duröhre.de](https://xn--durhre-yxa.de) |https://xn--durhre-yxa.de/dns-query | :x: | :x: | :heavy_check_mark: | |
| [easy hns](https://easyhns.com/) | https://dns.easyhns.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot, also resolve handshake domains |
| [ekinao](https://www.ekinao.com/publicdns.html) | https://dns.ekinao.com/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no logging, dnssec, no filter |
| [elemental software](https://elemental.software) | https://dns.elemental.software/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [envs.net](https://help.envs.net/#public_dns-server) |https://dns.envs.net/dns-query | :x: | :x: | :heavy_check_mark: | |
| [faked.org](https://dns.faked.org/dns-query) | https://dns.faked.org/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot & doq |
| [familiamv.net](https://dnsvps.familiamv.net/dns-query) | https://dnsvps.familiamv.net/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, use cloudflare upstream, support dot |
| [fancyorg.at](https://dns.fancyorg.at/dns-query) | https://dns.fancyorg.at/dns-query | :x: | :x: | :heavy_check_mark: | block ads |
| [farshidhakimy.de](https://dns.farshidhakimy.de/dns-query) | https://dns.farshidhakimy.de/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use adguard browsing security web service, support dot |
| [fdn](https://www.fdn.fr/) - french data network | https://ns0.fdn.fr/dns-query <br> https://ns1.fdn.fr/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no log, no filter, dnssec, dot … ([more informations in french](https://www.fdn.fr/ouverture-des-services-dot-doh/)) |
| [feroz](https://padlock.argh.in/2019/07/11/dns-over-https.html) | https://doh.li/dns-query | :x: | :x: | :heavy_check_mark: | use cloudflare upstream |
| [ffmuc.net](https://ffmuc.net/wiki/doku.php?id=knb:dohdot_en) | https://doh.ffmuc.net/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | doh & dot server of freifunk münchen. no logging, no filter, dnssec, opennic, own recursion. more in our [wiki](https://ffmuc.net/wiki/doku.php?id=knb:dohdot_en) |
| [floriantinney.de](https://dns.floriantinney.de/dns-query) | https://dns.floriantinney.de/dns-query | :x: | :x: | :heavy_check_mark: | use adguard browsing security web service, support dot |
| [foundation for applied privacy](https://applied-privacy.net/services/dns/) | https://doh.applied-privacy.net/query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | no query/ip logging, no filtering, qname minimization, no edns client subnet, tls 1.3, dnssec, rfc7706, rfc8198, dot |
| [furrix vix](https://furrix.zone/?page=nss) | https://dns.furrix.zone/dns-query | :x: | :x: | :heavy_check_mark: | opennic compatible with support for dot and doh. small community project providing two name servers over ipv4/ipv6. hosted in kansas city, mo, us. used to be operated by marbled fennec networks. |
| [futadns](https://site.futa.gg/) | https://doh.futa.gg/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot through `dot.futa.gg` |
| [gamban](https://gamban.com/) |https://dns.gamban.com/dns-query | :x: | :x: | :heavy_check_mark: | |
| [google](https://developers.google.com/speed/public-dns/docs/doh) | https://dns.google/dns-query <br> dns64: https://dns64.dns.google/dns-query <br> https://8888.google/dns-query <br> https://8.8.8.8/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | full rfc 8484 support, edns, dnssec, no filtering, support dot |
| [guardio](https://guard.io/) |https://dns.guard.io/dns-query | :x: | :x: | :heavy_check_mark: | |
| [hafnova](https://www.hafnova.com/) |https://secure.hafnova.com/dns-query | :x: | :x: | :heavy_check_mark: | |
| [hagezi dns](https://github.com/hagezi/dns-servers) | germany, falkenstein https://root.hagezi.org/dns-query<br>germany, nuremberg https://wurzn.hagezi.org/dns-query<br>finland, helsinki https://juuri.hagezi.org/dns-query<br>germany, nuremberg https://ctif.hagezi.org/dns-query | :x: | :x: | :heavy_check_mark: | free, non-commercial eu public dns servers with security filtering |
| [hakase](https://haka.se) | https://dns.haka.se/dns-query | :x: | :x: | :heavy_check_mark: | block ads |
| [hostuxdns](https://dns.hostux.net) standard | https://dns.hostux.net/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | run by hostux. dnssec, no edns client-subnet, dns queries never written to disk, http/2 and http/3, also dot and doq, hosted in luxembourg. |
| [hostuxdns](https://dns.hostux.net) | balanced (ads, trackers): https://dns.hostux.net/ads <br> family (balanced + adult, gambling): https://dns.hostux.net/family <br> strict (balanced + tracking, threats): https://dns.hostux.net/strict | :heavy_check_mark: | :x: | :heavy_check_mark: | run by hostux. dnssec, no edns client-subnet, dns queries never written to disk, http/2 and http/3, also dot and doq, custom profiles from 30 blocklists, hosted in luxembourg. |
| [huque](https://doth.huque.com/dns-query) | https://doth.huque.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [in-berlin](https://wiki.in-berlin.de/dns) | https://dns1.in-berlin.de/dns-query<br>https://dns2.in-berlin.de/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [inforlogia](https://inforlogia.com) | https://dns.inforlogia.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot & doq |
| [internet initiative japan](https://public.dns.iij.jp/) | https://public.dns.iij.jp/dns-query | :x: | :x: | :heavy_check_mark: | planned to run until march 2027, support dot |
| [kapite.in](https://dns.kapite.in/dns-query) | https://dns.kapite.in/dns-query | :x: | :x: | :heavy_check_mark: | block ads & gambling, use cloudflare upstream with malware filtering and adguard browsing security web service, support dot & doq |
| [kernel error](https://www.kernel-error.de/2026/01/03/bind-9-20-auf-freebsd-15-dns-over-tls-dot-und-dns-over-https-doh-sicher-konfigurieren/) | https://dns.kernel-error.de/dns-query | :x: | :x: | :heavy_check_mark: | dnssec-validating, support dot & doq, [privacy-policy](https://dns.kernel-error.de/privacy-en) |
| [kescher](https://dns.kescher.at) | https://dns.kescher.at/dns-query | :x: | :x: | :heavy_check_mark: | dnssec-validating, support dot & doq |
| [koala](https://koala.us.to) | https://dns.koala.us.to/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, support dot |
| [kosan](https://kosan.moe) | https://dns.kosan.moe/dns-query | :x: | :x: | :heavy_check_mark: | block ads |
| [krctech.dev](https://adblock.krctech.dev/dns-query) | https://adblock.krctech.dev/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot & doq |
| [l337.site](https://dns.l337.site/dns-query) | https://dns.l337.site/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot & doq |
| [la contre-voie](https://lacontrevoie.fr/en/services/doh/) | https://doh.lacontrevoie.fr/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | supports dnssec and ipv6, not logging queries' content, uses [unbound](https://github.com/nlnetlabs/unbound/). commits for net neutrality, hosted in france. |
| [le_dns](https://ledns.eu/) | https://ledns.eu/dns-query | :x: | :x: | :heavy_check_mark: | support dot & doq |
| [liberador.net](https://liberador.net) | https://dns.liberador.net | :x: | :x: | :heavy_check_mark: | support dot |
| [libredns](https://libredns.gr/) non-filtering | https://doh.libredns.gr/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | non-logging, opennic, support dot |
| [libredns](https://libredns.gr/) | adblocking: https://doh.libredns.gr/noads | :heavy_check_mark: | :x: | :heavy_check_mark: | non-logging, opennic, support dot |
| [loadlow.me](https://loadlow.me/dns-query) | https://loadlow.me/dns-query | :x: | :x: | :heavy_check_mark: | |
| [lobbygod](https://lobbygod.com/) | https://dns.lobbygod.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [luma medien](https://luma-medien.com) | https://dns.luma-medien.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use adguard browsing security web service, support dot & doq |
| [marasov.id](https://dns.marasov.id/dns-query) | https://dns.marasov.id/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream |
| [masters of cloud](https://www.masters-of-cloud.de/) | https://masters-of-cloud.de/dns-query | :x: | :x: | :heavy_check_mark: | opennic, support dot |
| [mateo.ovh](https://dns.mateo.ovh/dns-query) | https://dns.mateo.ovh/dns-query | :x: | :x: | :heavy_check_mark: | block ads & porn, use cloudflare upstream, adguard browsing security web service, support dot & doq |
| [mayx](https://mayx.eu.org) |https://dns.mayx.eu.org/dns-query | :x: | :x: | :heavy_check_mark: | |
| [meddy94.de](https://adguard.meddy94.de/dns-query) | https://adguard.meddy94.de/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, support dot |
| [mmmalia.com](https://doh.mmmalia.com/dns-query) | https://doh.mmmalia.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads & porn, use adguard parental control web service |
| [mydns.network](https://mydns.network) uncensored | https://freedom.mydns.network/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | public doh server powered by cloudflare workers. uniquely disguises your queries by relaying queries your behalf to upstream doh servers with no ip address information. |
| [mydns.network](https://mydns.network) | paranoia (no google/cloudflare): https://paranoia.mydns.network/dns-query <br> adblocking: https://adblock.mydns.network/dns-query <br> family: https://family.mydns.network/dns-query | :x: | :x: | :heavy_check_mark: | public doh server powered by cloudflare workers. uniquely disguises your queries by relaying queries your behalf to upstream doh servers with no ip address information. [open source](https://github.com/matthewgall/doh-proxy), deploy your own instance at any time! also support dot |
| [mzj technology](https://mzjtechnology.com) | https://dns.mzjtechnology.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [nashkan.net](https://ae-fuj-w-p-1.nashkan.net/dns-query) | https://ae-fuj-w-p-1.nashkan.net/dns-query<br>https://ae-fuj-w-p-2.nashkan.net/dns-query<br>https://ae-fuj-w-p-3.nashkan.net/dns-query<br>https://gb-lon-w-p-2.nashkan.net/dns-query<br>https://ro-buc-w-p-1.nashkan.net/dns-query<br>https://sg-w-p-1.nashkan.net/dns-query<br>https://us-nyc-w-p-1.nashkan.net/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream with malware filtering |
| [neeb.it](https://dns.neeb.it/dns-query) | https://dns.neeb.it/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [nextdns](https://nextdns.io) | https://dns.nextdns.io | :x: | :heavy_check_mark: | :heavy_check_mark: | the first cloud-based private dns service that gives you full control over what is allowed and what is blocked on the internet. 300,000 domain resolution per month is free with non-filtering afterward until the end of the month. granular dashboard, each account can create multiple configurations, which can be used for multiple devices with prefixes to track activities on the dashboard. [create a config id](https://my.nextdns.io/start), support dot & doq |
| [nick slowinski](https://nick-slowinski.de) | https://dns.nick-slowinski.de/dns-query | :x: | :x: | :heavy_check_mark: | block ads |
| [nicolas dorriere](https://nicolas-dorriere.fr/dns/) | dilution upstreams <br> https://doh-dilution-to-upstreams-adguardhome.nicolas-dorriere.fr/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | _dilution upstreams_ <br> adguard home - dilution 10 upstreams - load-balancing mode - self-hosted in france - adblock (5 lists) - dnssec - no filter - no logging - cache - dns request ~90ms |
| [njalla](https://dns.njal.la/) | https://dns.njal.la/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | non logging, based in sweden |
| [novg.net](https://dns.novg.net/dns-query) | https://dns.novg.net/dns-query | :x: | :x: | :heavy_check_mark: | |
| [null31](https://ibuki.cgnat.net) | https://ibuki.cgnat.net/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | based in brazil / doh-server (nginx - unbound) / dot-server (unbound) / dnssec / qname minimization / uncensored / no logging, no ecs, hosted on oracle cloud vps by [null31](https://gitlab.com/null31/dot-doh-public-config), support dot |
| [omada](https://omada.cafe/services/dns) | https://dns.omada.cafe/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, also support dot |
| [openbld.net](https://openbld.net/) | https://ada.openbld.net/dns-query | :x: | :x: | :heavy_check_mark: | block ads, malicious. support dot, doh - http/2, tlsv1.3. without dns leaks. use own upstreams and update services. |
| [openloop](https://openloophealth.com/) | https://ag.apollohct.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [paesadns](https://milgradesec.github.io/paesadns/) | https://dns.paesa.es/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | adblocking, non-logging, use cloudflare upstream with malware filtering |
| [paulo](https://paulo.nom.za) |https://dns.paulo.nom.za/dns-query | :x: | :x: | :heavy_check_mark: | |
| [pavol decky](https://decky.eu) | https://dns.decky.eu/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [plan9-dns](https://github.com/jlongua/plan9-dns) |new jersey: https://kronos.plan9-dns.com/dns-query<br>mexico: https://helios.plan9-dns.com/dns-query | :x: | :x: | :heavy_check_mark: | |
| [plumedns](https://plumedns.com) | https://privacy.plumedns.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot & doq |
| [practically unhackable](https://practicallyunhackable.com/dns) | https://dns.practicallyunhackable.com/dns-query | :x: | :x: | :heavy_check_mark: | also support dot |
| [publicarray dns.seby.io](https://doh.seby.io/dns-query) | https://doh.seby.io/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | australian server that runs [@m13253's go implementation](https://github.com/m13253/dns-over-https), opennic, unbound with dnssec, no ecs, and no logs. support dot |
| [quad9](https://quad9.net) no filter | 9.9.9.10 (no threat blocking): for users who want to take advantage of privacy-first recursive dns service, but do not want threat blocking. <br> https://dns10.quad9.net/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | 9.9.9.10 - no malware blocking, no dnssec validation |
| [quad9](https://quad9.net) | 9.9.9.9 (secure): a threat-blocking, privacy-first recursive dns service. <br> https://dns.quad9.net/dns-query <br> https://dns9.quad9.net/dns-query <br><br> 9.9.9.11 (secure + ecs): for users who do not route to the closest-possible quad9 location, use 9.9.9.11 for better cdn performance. <br> https://dns11.quad9.net/dns-query <br><br> 9.9.9.12 (no threat blocking + ecs): for users who do not route to the closest-possible quad9 location, and also do not want threat blocking, use 9.9.9.12 for better cdn performance. <br> https://dns12.quad9.net/dns-query | :x: | :x: | :heavy_check_mark: | <br> _dns9.quad9.net is another alias for dns.quad9.net, see: https://quad9.net/news/blog/doh-with-quad9-dns-servers_ <br><br> 9.9.9.9 - malware blocking, dnssec validation <br> 9.9.9.11 - malware blocking, dnssec validation, ecs enabled <br> 9.9.9.12 - no malware blocking, no dnssec validation, ecs enabled, support dot |
| [quiet rocks](https://quiet.rocks) | https://dns.quiet.rocks/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [qwer dns](https://dns.qwer.pw) | https://dog.dns.qwer.pw/dns-query<br>https://tiger.dns.qwer.pw/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot on port 853 and doq on port 784 |
| [redhosting.com.ar](https://dns.redhosting.com.ar/dns-query) | https://dns.redhosting.com.ar/dns-query | :x: | :x: | :heavy_check_mark: | block ads & gambling, use cloudflare upstream, support dot |
| [regiopolis.cloud](https://regiopolis.cloud/dns-query) | https://regiopolis.cloud/dns-query | :x: | :x: | :heavy_check_mark: | |
| [restena](https://www.restena.lu/en/document/190-configuring-your-server-public-dns-resolver) | https://dnspub.restena.lu/dns-query | :x: | :x: | :heavy_check_mark: | dnssec validation, support dot |
| [retakecs](https://retakecs.com/) | https://dns.retakecs.com/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, use adguard browsing security web service, support dot & doq |
| [rethinkdns](https://www.rethinkdns.com/) | non-filtering: https://sky.rethinkdns.com/dns-query <br> oisd: https://sky.rethinkdns.com/1:iaagaa== | :x: | :x: | :heavy_check_mark: | [an open-source stub resolver](https://github.com/serverless-dns/serverless-dns) running in 200+ locations world-wide on cloudfare's network. fast, secure, private, transparent, configurable dns resolver. no ecs. implements cname cloaking. no-logs. [code](https://github.com/celzero/rethink-app). [configure custom blocklists](https://rethinkdns.com/configure) with doh and dot option |
| [robingroppe.de](https://www.robingroppe.de/serverzeug/dns-server) | https://dns.rbn.gr/dns-query | :x: | :x: | :heavy_check_mark: | malware blocking, dnssec validation, support dot |
| [roedel.cloud](https://dns.roedel.cloud/dns-query) | https://dns.roedel.cloud/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot & doq |
| [safeserve](https://www.namecheap.com/dns/free-public-dns/) | https://safeservedns.com/dns-query | :x: | :x: | :heavy_check_mark: | operated by namecheap, support dot |
| [shoupperuser.com](https://adguard.shoupperuser.com/dns-query) | https://adguard.shoupperuser.com/dns-query | :x: | :x: | :heavy_check_mark: | ad & porn blocking, use adguard browsing security and parental control web service, support dot |
| [silen.org](https://dns.silen.org/dns-query) | https://dns.silen.org/dns-query | :x: | :x: | :heavy_check_mark: | block ads |
| [simplylinux.ch](https://dns.simplylinux.ch/dns-query) | https://dns.simplylinux.ch/dns-query | :x: | :x: | :heavy_check_mark: | support dot & doq |
| [skrep.eu](https://dns.skrep.eu/dns-query) | https://dns.skrep.eu/dns-query | :x: | :x: | :heavy_check_mark: | opennic, block ads, support dot & doq |
| [slinkyman.net](https://dns.slinkyman.net/dns-query) | https://dns.slinkyman.net/dns-query | :x: | :x: | :heavy_check_mark: | adblocking, use cloudflare upstream, support dot |
| [smartguard](https://www.smartguard.io/en#server) | https://dns.smartguard.io/dns-query | :x: | :x: | :heavy_check_mark: | customizable policy and filtering, support dot |
| [startup stack](https://startupstack.tech) | https://dns.startupstack.tech/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [stirringphoto.com](https://dns.stirringphoto.com/dns-query) | https://dns.stirringphoto.com/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [sunet dns](https://wiki.sunet.se/display/dns/sunet+dns) | https://resolver.sunet.se/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [switch](https://www.switch.ch/en/switch-public-dns) | https://dns.switch.ch/dns-query | :x: | :x: | :heavy_check_mark: | block porn & gambling, support dot |
| [sz dns](https://www.sz-dns.com) | https://doh.sz-dns.com/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot & doq |
| [telekom deutschland](https://telekomhilft.telekom.de/t5/offentliche-tests-umfragen/telekom-hilft-labor-testet-mit-uns-dns-over-https/m-p/5008054) | https://dns.telekom.de/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [thegreatazizi](https://github.com/thegreatazizi/secure-dns-over-https-cloudflare-worker) all | https://dns.theazizi.ir/dns-query | :x: | :x: | :heavy_check_mark: | full mixed resolver pool. |
| [tiarap](https://doh.tiar.app/) | https://doh.tiar.app/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | block ads, tracking, malware, scam and phising domains. no logging, [dns0x20](https://tools.ietf.org/html/draft-vixie-dnsext-dns0x20-00), no [ecs](https://tools.ietf.org/html/rfc7871), dnssec validation |
| [tipsycoffee](https://tipsy.coffee) | https://dns.tipsy.coffee/dns-query | :x: | :x: | :heavy_check_mark: | block ads & gambling, support dot |
| [tls-data.de](https://dns.tls-data.de/dns-query) | https://dns.tls-data.de/dns-query | :x: | :x: | :heavy_check_mark: | |
| [uncensoreddns](https://blog.uncensoreddns.org/dns-servers/) | https://anycast.uncensoreddns.org/dns-query | :x: | :x: | :heavy_check_mark: | support dot & doq |
| [unruly citizen](https://www.unrulycitizen.com/index.html#dns) | https://xyz01-srv.unrulycitizen.com/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | support dot & doq |
| [unx.io](https://dns.unx.io/dns-query) | https://dns.unx.io/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream, support dot |
| [usable privacy](https://docs.usableprivacy.com/dns) | https://adfree.usableprivacy.net/dns-query | :x: | :x: | :heavy_check_mark: | block ads, support dot |
| [v.recipes](https://v.recipes/dns/) unfiltered | https://v.recipes/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | all variants benefit from anycast network, per-request pacing, and some more optimizations (doh3, caching, etc.). see [the real-time dns metrics and performance data](https://v.recipes/analytics) for information such as cache hit rate, requests over time, and more. check the page directly for other information such as notes and [technical details](https://v.recipes/docs/dns/). |
| [v.recipes](https://v.recipes/dns/) | adblock: https://v.recipes/dns-adblock<br>ecs optimized: https://v.recipes/dns-ecs | :x: | :x: | :heavy_check_mark: | all variants benefit from anycast network, per-request pacing, and some more optimizations (doh3, caching, etc.). see [the real-time dns metrics and performance data](https://v.recipes/analytics) for information such as cache hit rate, requests over time, and more. check the page directly for other information such as notes and [technical details](https://v.recipes/docs/dns/). |
| [vaioswolke.xyz](https://dns.vaioswolke.xyz/dns-query) | https://dns.vaioswolke.xyz/dns-query | :x: | :x: | :heavy_check_mark: | |
| [w3c tag](https://w3ctag.org) | https://dns.w3ctag.org/dns-query | :x: | :x: | :heavy_check_mark: | support dot |
| [waringer-atg.de](https://abel.waringer-atg.de/dns-query) | https://abel.waringer-atg.de/dns-query | :x: | :x: | :heavy_check_mark: | |
| [wikimedia dns](https://wikitech.wikimedia.org/wiki/wikimedia_dns) | https://wikimedia-dns.org/dns-query | :x: | :heavy_check_mark: | :heavy_check_mark: | no filtering, no ecs except for wikimedia-run servers, qname minimization enabled, dnssec validation enforced. requests are served by the nearest wikimedia data center, support dot |
| [yunzheng lab dns](https://orbit.yunzheng.space/public-resolver/) unfiltered | https://dns.yunzheng.space/dns-query | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | anycast, dnssec validation, no logging, support dot & doq. run by a non-profit research lab (as204921) |
| [yunzheng lab dns](https://orbit.yunzheng.space/public-resolver/) | filtered (ads, trackers, malware): https://filter.dns.yunzheng.space/dns-query | :heavy_check_mark: | :x: | :heavy_check_mark: | anycast, dnssec validation, no logging, support dot & doq. run by a non-profit research lab (as204921) |
| [zdn.ro](https://zdn.ro) | https://zdn.ro/dns-query | :x: | :x: | :heavy_check_mark: | block ads, use cloudflare upstream and adguard browsing security web service, support dot & doq |

<!-- end of table -->
<!-- To Editors: please do not remove above end-of-table marker, thank you. -->

- `No Logging`: The server operator does not log clients' IP addresses or DNS queries. [Truncated IP addresses](https://00f.net/2025/10/27/ip-anonymization/) should not be considered anonymous.
- `No Filter`: The service does not filter or block any domains. Resolvers enabling [DNS rebinding filter](https://github.com/DNSCrypt/dnscrypt-resolvers/issues/813) is considered filtering.
- `DNSSEC`: The service validates DNSSEC signatures. Test this using: `dig +dnssec dnssec-failed.org A +noall +answer`

Please ensure that comments and status flags (`:heavy_check_mark:` or `:x:`) are filled in accurately. Take a look at `AdGuard` section for example.

- Working servers can be tested like this:

```
> Resolve `icann.org` using the DoH server. This uses the standard DNS wire-format message.
curl -v -H 'Accept: application/dns-message' \
  'https://{DOH_SERVER_HERE}/dns-query?dns=AAABAAABAAAAAAAAA3d3dwVpY2FubgNvcmcAAAEAAQ'
> Resolve `icann.org` using the DoH server's JSON API. This format is unofficial, so not all DoH servers support it.
curl -v -H 'Accept: application/dns-json' \
  'https://{DOH_SERVER_HERE}/dns-query?name=icann.org&type=A'
> Resolve `example.com` using DoH, then send a HEAD request.
curl --doh-url 'https://{DOH_SERVER_HERE}/dns-query' --head https://example.com
```

- [Download this data as JSON or DNS Stamp format](https://github.com/dohduuh/DNS-over-HTTPS/)

---

# Supported in browsers and clients

|Name|Version|Comments|
|----|-------|----|
|Firefox|62| [Firefox DNS-over-HTTPS](https://support.mozilla.org/en-US/kb/dns-over-https#w_configure-doh-protection-settings) |
|[Bromite](https://www.bromite.org/)|67.0.3396.88|[How to enable DoH](https://github.com/bromite/bromite/wiki/Enabling-DNS-over-HTTPS)|
|curl| 7.62.0 | See [DOH-implementation](DOH-implementation) |
|[OkHttp](https://github.com/square/okhttp/tree/master/okhttp-dnsoverhttps)| 3.11 | See [Providers](https://github.com/square/okhttp/blob/master/okhttp-dnsoverhttps/src/test/java/okhttp3/dnsoverhttps/DohProviders.java) |
| [curl-doh](https://github.com/curl/doh) | n/a | basic stand-alone DoH client that uses curl |
| Chrome | 66 | https://support.google.com/chrome/answer/10468685#zippy=%2Cuse-a-secure-connection-to-look-up-sites-ip-addresses |
| Windows | 11 | https://learn.microsoft.com/en-us/windows-server/networking/dns/doh-client-support |
| iOS & macOS | iOS 14 & macOS 11 | https://dns.notjakob.com/ | 
| Android || [Intra](https://github.com/Jigsaw-Code/Intra) & [Nebulo](https://github.com/Ch4t4r/Nebulo)


# DoH Software

| Name | Author | Comments |
|----|-------|----|
|[Acrylic DNS](https://mayakron.altervista.org/support/acrylic/Home.htm)| Massimo Fabiano | Cache DNS server for Windows. Support DOH, DOT and DNS-over-proxy |
|[AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)|AdGuard|Network-wide ads & trackers blocking DNS server that can call and provide DoT, DoH & DoQ service
|[DOHD](https://github.com/dyne/dohd)|[Dyne.org](https://dyne.org)|Very fast and lightweight daemon written in C functioning as a simple proxy for DNS queries over HTTPS using the HTTP/2 protocol and WolfSSL.
|[Encrypted DNS Server](https://github.com/jedisct1/encrypted-dns-server)|Frank Denis|can serve DNSCrypt and DoH traffic simultaneously,  written in Rust.|
|[FDNS](https://github.com/netblue30/fdns)|netblue30|Firejail DNS-over-HTTPS Proxy Server|
|[Intra](https://github.com/Jigsaw-Code/Intra) | Jigsaw | DoH client for Android
|[Nebulo](https://github.com/Ch4t4r/Nebulo) | [Daniel Wolf](https://github.com/Ch4t4r) | DoH client for Android
|[dns-over-https](https://github.com/m13253/dns-over-https)|Star Brilliant| server-side and client-side implementation, written in Golang|
|[doh-proxy](https://github.com/jedisct1/rust-doh)|Frank Denis| server-side proxy in rust|
|[jDnsProxy](https://github.com/moparisthebest/jDnsProxy)|Travis Burtrum| DNS proxy and cache, implementing [DNS-over-TLS](https://tools.ietf.org/html/rfc7858), [DNS-over-HTTPS](https://tools.ietf.org/html/draft-hoffman-dns-over-https), and [Serve-Stale](https://tools.ietf.org/html/draft-ietf-dnsop-serve-stale)|


# DoH Tools

| Name | Author | Comments |
|----|-------|----|
|[DoH](https://github.com/NotMikeDEV/DoH)|NotMikeDEV|A single PHP file to add DoH forwarder on any PHP-capable server
|[EasyDoH](https://github.com/ElevenPaths/EasyDoH)|ElevenPaths| a simple [add-on for Firefox](https://addons.mozilla.org/es/firefox/addon/easydoh/) that allows one to easily activate DNS over HTTPS and its working mode with just one click.|
|[Encrypted-DNS](https://github.com/Siujoeng-Lau/Encrypted-DNS)|Siujoeng Lau| DNS-over-HTTPS forwarder written in Python|
|[RouteDNS](https://github.com/folbricht/routedns)|Frank Olbricht| a flexible stub resolver, proxy, and router with support for DoH, DoT, and plain DNS written in Go.|
|[Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer)|Technitium|A FOSS, cross-platform DNS Server written in C# that can consume as well as host DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT) services.
|[bulldohzer](https://github.com/commonshost/bulldohzer) | Commonshost | Benchmark DoH and Do53 servers
|[coredns](https://github.com/coredns/coredns)|Cloudflare| CoreDNS is a DNS server/forwarder, written in Go from the Cloud Native Computing Foundation. |
|[dealdoh](https://github.com/noglitchyo/dealdoh)|Maxime Elomari| a middleware to proxy DoH requests to different DNS upstreams, written in PHP.|
|[dns2doh](https://github.com/bagder/dns2doh)|Daniel| tool for generating DOH responses and questions.|
|[dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)|Frank Denis|dnscrypt-proxy 2 - A flexible DNS proxy, with support for encrypted DNS protocols.|
|[dnsdist](https://dnsdist.org/)|PowerDNS|supports doh, see <https://dnsdist.org/guides/dns-over-https.html>|
|[dnsproxy](https://github.com/AdguardTeam/dnsproxy)|AdGuard|A simple DNS proxy server written in Go that can forward and serve DoT, DoH & DoQ.
|[dnss](https://github.com/albertito/dnss)|Alberto Bertogli|daemon written in Go which acts as a proxy (the most common use case), and as a server (in case you want end-to-end control).|
|[docker-dnsproxy](https://github.com/coolquasar/dnsproxy)| @coolquasar | Complete DoH, DoT, and DoQ stack in docker based on Adguard home dnsproxy project. Could host DoH, DoT and DoQ quickly in a cloud server, and run respective clients in local Docker env. It has been tested in Raspberry PI as well |
|[docker-doh](https://github.com/satishweb/docker-doh)| @satishweb | Complete Docker stack using Star Brilliant's dns-over-https and Docker Flow Proxy |
|[doh-cf-workers](https://github.com/tina-hello/doh-cf-workers)|tina-hello|A single JS file to forward DoH to DoH on Cloudflare Workers
|[doh-gcf](https://github.com/tina-hello/doh-gcf)|tina-hello|A single C# file to forward DoH to DoH/Do53 on Google Cloud Function 
|[doh-js-client](https://github.com/sc0Vu/doh-js-client)|Peter Lai| client-side implementation of DoH, can be used in nodejs backend.|
|[doh-php-client](https://github.com/dcid/doh-php-client)|Daniel Cid| can be used to test and run DoH requests via PHP applications.|
|[doh-proxy](https://facebookexperimental.github.io/doh-proxy/)|Facebook| tools for DoH|
|[dohjs](https://github.com/byu-imaal/dohjs) | [BYU IMAAL](https://imaal.byu.edu) | Client DoH JavaScript library for accessing DNS information from web applications. Can be tested at [dohjs.org](https://dohjs.org)
|[godnsbench](https://github.com/ameshkov/godnsbench) | Andrey Meshkov | Benchmark DoH, Do53, DoT and DoQ servers.
|[h2odoh](https://github.com/xm74/h2odoh)|Max Kostikov| an implementation with H2O HTTP/2 server using embedded mruby.|
|[kdig](https://gitlab.nic.cz/knot/knot-dns)|CZ.NIC|Utility that sends one or more DNS queries to a nameserver. Each query can have individual settings, or it can be specified globally via common settings, which must precede query specification. This utility supports DoH.
|[nss-tls](https://github.com/dimkr/nss-tls)|Dima Krasner| a daemon that makes gethostbyname(), getaddrinfo(), etc. happen through DoH, without any change to applications, thus transparently migrating all applications that don't use their own resolver (like some browsers) from DNS to DoH.|
|[quart-doh](https://github.com/treussart/quart-doh)|Matthieu Treussart| HTTP/2 server who serves a DOH proxy written in Python, with [Quart](https://pgjones.gitlab.io/quart/index.html) Python web microframework.|
|[serverless-dns](https://github.com/serverless-dns/serverless-dns)|[RethinkDNS](https://rethinkdns.com/)| Host your own RethinkDNS instance on Cloudflare Worker, support customizable filter from URL parameter |
