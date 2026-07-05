# 40 Years of Encoding Flexibility

Presentation materials and an interactive companion tool for a talk on how the
**GSM MAP protocol's BER (Basic Encoding Rules) flexibility** can be abused to
bypass SS7 signalling firewalls and message filters.

The core thesis: a single value can have multiple legal encodings under BER.
When a firewall recognises one encoding but a downstream network element accepts
another, an attacker can craft a syntactically valid MAP operation that the
firewall fails to parse — and many implementations **default to permit** on a
decode failure rather than failing closed. The specification itself provides the
ammunition; implementation gaps provide the targets.

## Contents

| File | Description |
| --- | --- |
| `40_Years_Deck_fullscreen.html` | The full-screen slide deck. Self-contained, single-file HTML — open in a browser and present. |
| `40_Years_Presenter.html` | A two-window presenter view (speaker notes + slides) driving the same deck. |
| `map_ber_fuzzer (1).html` | An interactive MAP/BER fuzzer that demonstrates the encoding variations described in the talk. |

All three are standalone HTML files with no build step, server, or external
dependencies. Just open them in a modern browser.

## The fuzzer

`map_ber_fuzzer (1).html` is a browser-based tool that generates BER-encoded
variations of GSM MAP operations to explore encoding ambiguities. It covers MAP
operations including:

- SendRoutingInfo (SRI)
- UpdateLocation (UL) / CancelLocation (CL) / PurgeMS
- SendAuthInfo (SAI) / AuthFailureReport (AFR)
- ProvideSubscriberInfo (PSI) / ProvideRoamingNumber (PRN)
- AnyTimeInterrogation (ATI) / AnyTimeModification (ATM)
- InsertSubscriberData (ISD) / DeleteSubscriberData (DSD)

Features:

- **Field-level and whole-operation fuzzing** — target a single field (required
  or optional) or fuzz all fields at once.
- **Known bypasses** — a catalogue of documented encoding tricks that have
  worked against real filters.
- **"What hasn't been tried"** — encoding variations that remain unexplored.
- **Raw hex input/output** — paste hex bytes in, inspect the encoded result.
- **Export** — TSV, JSON, raw hex, and copy-to-clipboard.

## Usage

```sh
# macOS
open "40_Years_Deck_fullscreen.html"
open "40_Years_Presenter.html"
open "map_ber_fuzzer (1).html"
```

Or drag any file into a browser window.

## Disclaimer

These materials are for **educational and defensive security research**. The
takeaway of the talk is a defensive one: **fail closed on decode failure**,
canonicalise before filtering, and share threat intelligence on observed
encodings. Use responsibly and only against systems you are authorised to test.
