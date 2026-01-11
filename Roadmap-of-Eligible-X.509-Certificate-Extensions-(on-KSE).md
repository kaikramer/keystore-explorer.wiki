> [!NOTE]
>Here is a wiki page about the _"Roadmap of Eligible X.509 Certificate extensions (on KSE)"_, first initiated into:
>- [[Cert. Ext.][Wanted feature] Request to decode all the 'PKIX certificate extensions' [id-pe] (1.3.6.1.5.5.7.1.x OID) certificate extension values #688](https://github.com/kaikramer/keystore-explorer/issues/688)

> [!TIP]
You can modify, add, update any part in order to plan the Roadmap of KSE.

# Legend for all tables

Symbol | Meaning
:---: | ---
✅ | managed in _current_ KSE
🔷 | partially managed in KSE
🔴 | not managed in KSE
👍 | qualified for inclusion
👎 | not qualified for inclusion

# PKIX Certificate Extension (`1.3.6.1.5.5.7.1.*`)

Decimal | Description | Reference | Supported in KSE _(5.6.0)_ | Eligible on KSE <br>_(qualified for inclusion)_ | PR <br>or Internal Ref.
--- | --- | --- | :---: | :---: | ---
1 | id-pe-authorityInfoAccess | [RFC 2459](https://datatracker.ietf.org/doc/rfc2459) | 🔷 <br>_(only up to `1.3.6.1.5.5.7.48.5`)_<br>[_see table below_](#id-pe-authorityinfoaccess-or-id-pe-subjectinfoaccess-136155748) | 👍 
2 | id-pe-biometricInfo | ~RFC 3039~ [RFC 3739](https://datatracker.ietf.org/doc/rfc3739) | ✅ |  -
3 | id-pe-qcStatements | ~RFC 3039~ [RFC 3739](https://datatracker.ietf.org/doc/rfc3739) | 🔷 <br>_(only up to `0.4.0.1862.1.6`)_ | 👍 
4 | id-pe-ac-auditIdentity | [RFC 3281](https://datatracker.ietf.org/doc/rfc3281) | 🔴
5 | id-pe-ac-targeting | [Reserved and Obsolete] | 🔴 | 👎 
6 | id-pe-aaControls | [RFC 3281](https://datatracker.ietf.org/doc/rfc3281) | 🔴
7 | id-pe-ipAddrBlocks | [RFC 3779](https://datatracker.ietf.org/doc/rfc3779) | 🔴
8 | id-pe-autonomousSysIds | [RFC 3779](https://datatracker.ietf.org/doc/rfc3779) | 🔴
9 | id-pe-sbgp-routerIdentifier | [Reserved and Obsolete] | 🔴 | 👎 
10 | id-pe-ac-proxying | [RFC 3281](https://datatracker.ietf.org/doc/rfc3281) | 🔴
11 | id-pe-subjectInfoAccess | [RFC 3280](https://datatracker.ietf.org/doc/rfc3280) | 🔷 <br>_(only up to `1.3.6.1.5.5.7.48.5`)_<br>[_see table below_](#id-pe-authorityinfoaccess-or-id-pe-subjectinfoaccess-136155748) | 👍
12 | id-pe-logotype | [RFC 9399](https://datatracker.ietf.org/doc/rfc9399) | ✅ or 🔷| -
13 | id-pe-wlanSSID | [RFC 4334](https://datatracker.ietf.org/doc/rfc4334) | 🔴
14 | id-pe-proxyCertInfo | [RFC 3820](https://datatracker.ietf.org/doc/rfc3820) | 🔴
15 | id-pe-acPolicies | [RFC 4476](https://datatracker.ietf.org/doc/rfc4476) | 🔴
16 | id-pe-warranty | [RFC 4059](https://datatracker.ietf.org/doc/rfc4059) | 🔴
17 | id-pe-sim | [Reserved and Obsolete] | 🔴 | 👎 
18 | id-pe-cmsContentConstraints | [RFC 6010](https://datatracker.ietf.org/doc/rfc6010) | 🔴
19 | id-pe-otherCerts | [RFC 5697](https://datatracker.ietf.org/doc/rfc5697)<br>[RFC 5055](https://datatracker.ietf.org/doc/rfc5055/) | 🔴
20 | id-pe-wrappedApexContinKey | [RFC 5934](https://datatracker.ietf.org/doc/rfc5934) | 🔴
21 | id-pe-clearanceConstraints | [RFC 5913](https://datatracker.ietf.org/doc/rfc5913) | 🔴
22 | id-pe-skiSemantics | [Reserved and Obsolete] | 🔴 | 👎 
23 | id-pe-nsa | [RFC 7169](https://datatracker.ietf.org/doc/rfc7169) | 🔴 | 👎 
24 | id-pe-tlsfeature | [RFC 7633](https://datatracker.ietf.org/doc/rfc7633) | 🔴
25 | id-pe-mud-url | [RFC 8520](https://datatracker.ietf.org/doc/rfc8520) | 🔴
26 | id-pe-TNAuthList | [RFC 8226](https://datatracker.ietf.org/doc/rfc8226) | 🔴
27 | id-pe-JWTClaimConstraints | [RFC 8226](https://datatracker.ietf.org/doc/rfc8226) | 🔴
28 | id-pe-ipAddrBlocks-v2 | [RFC 8360](https://datatracker.ietf.org/doc/rfc8360) | 🔴
29 | id-pe-autonomousSysIds-v2 | [RFC 8360](https://datatracker.ietf.org/doc/rfc8360) | 🔴
30 | id-pe-mudsigner | [RFC 8520](https://datatracker.ietf.org/doc/rfc8520) | 🔴
31 | id-pe-acmeIdentifier | [RFC 8737](https://datatracker.ietf.org/doc/rfc8737) | 🔴
32 | id-pe-masa-url | [RFC 8995](https://datatracker.ietf.org/doc/rfc8995) | 🔴 | 👍 | [#708](https://github.com/kaikramer/keystore-explorer/pull/708)
33 | id-pe-eJWTClaimConstraints | [RFC 9118](https://datatracker.ietf.org/doc/rfc9118) | 🔴
34 | id-pe-nftypes | [RFC 9310](https://datatracker.ietf.org/doc/rfc9310) | 🔴
35 | id-pe-cmw | [RFC-ietf-rats-msg-wrap-22, Section 4.4](https://www.iana.org/go/draft-ietf-rats-msg-wrap-22#section-4.4) | 🔴
36 | id-pe-relatedCert | [RFC 9763](https://datatracker.ietf.org/doc/rfc9763) | 🔴

_(Ref. https://www.iana.org/assignments/smi-numbers/smi-numbers.xhtml#smi-numbers-1.3.6.1.5.5.7.1)_

## `id-pe-authorityInfoAccess` or `id-pe-subjectInfoAccess` (`1.3.6.1.5.5.7.48.*`)

Decimal | Description | Reference | Supported in KSE _(5.6.0)_ | Eligible on KSE <br>_(qualified for inclusion)_ 
--- | --- | --- | :---: | :---:
1 | id-ad-ocsp | [RFC 2459](https://datatracker.ietf.org/doc/rfc2459) | ✅
2 | id-ad-caIssuers | [RFC 2459](https://datatracker.ietf.org/doc/rfc2459) | ✅
3 | id-ad-timestamping | [RFC 3161](https://datatracker.ietf.org/doc/rfc3161) | ✅
4 | id-ad-dvcs | [RFC 3029](https://datatracker.ietf.org/doc/rfc3029) | 🔴
5 | id-ad-caRepository | [RFC 3280](https://datatracker.ietf.org/doc/rfc3280) | ✅
6 | id-ad-http-certs | [RFC 4387](https://datatracker.ietf.org/doc/rfc4387) | 🔴
7 | id-ad-http-crls | [RFC 4387](https://datatracker.ietf.org/doc/rfc4387) | 🔴
8 | id-ad-xkms | [Reserved and Obsolete] | 🔴 | 👎 
9 | id-ad-signedObjectRepository | [Reserved and Obsolete] | 🔴 | 👎 
10 | id-ad-rpkiManifest | [RFC 6487](https://datatracker.ietf.org/doc/rfc6487) | 🔴
11 | id-ad-signedObject | [RFC 6487](https://datatracker.ietf.org/doc/rfc6487) | 🔴
12 | id-ad-cmc | [RFC 6402](https://datatracker.ietf.org/doc/rfc6402) | 🔴
13 | id-ad-rpkiNotify | [RFC 8182](https://datatracker.ietf.org/doc/rfc8182) | 🔴
14 | id-ad-stirTNList | [RFC 8226](https://datatracker.ietf.org/doc/rfc8226) | 🔴

_(Ref. https://www.iana.org/assignments/smi-numbers/smi-numbers.xhtml#smi-numbers-1.3.6.1.5.5.7.48)_

---

🚧 _TBC..._ 🚧

---