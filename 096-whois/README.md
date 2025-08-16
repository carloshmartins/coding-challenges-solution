### 096 — Building Your Own Whois

Implement a simple `whois` client that speaks the WHOIS protocol (RFC 3912) over TCP port 43 to retrieve registration data for domains and IP addresses.

#### Overview
- **Protocol**: WHOIS (port 43), defined in [RFC 3912](https://www.rfc-editor.org/rfc/rfc3912)
- **Bootstrap server**: `whois.iana.org`
- **Goal**: Query IANA first, parse the response, follow `refer` servers until you reach the authoritative registry, and print the results.

#### CLI (example)
- Run with a domain or IP: `ccwhois example.com` or `ccwhois 149.72.235.118`
- Output: Raw WHOIS data from each hop, in order

#### Steps
- **Step 0**: Set up your dev environment, choose language, initialize repo.
- **Step 1**: Accept a domain name as the only argument. Connect to `whois.iana.org:43`, send the query followed by `\r\n`, read, and print the response.
- **Step 2**: Parse the response. Ignore comments (`%` prefix) and blank lines. Parse key-value pairs into a data structure.
- **Step 3**: Use the parsed `refer` field to identify the next WHOIS server (e.g., `whois.verisign-grs.com`). Query it and print the response.
- **Step 4**: Repeat: parse, follow `refer` if present, print each response until no further `refer`.
- **Step 5**: Support IP addresses as input. Test with something like `149.72.235.118`. Use results to identify the service/abuse contacts.

#### Going Further
- Add RDAP support (successor to WHOIS). See IANA/registry RDAP endpoints and object schemas.

#### Acceptance Criteria
- Domain query prints IANA response and follows `refer` chain to the registry.
- IP query prints the RIR response (e.g., ARIN/RIPE/APNIC/LACNIC/AFRINIC) and any referral chain.
- Parser correctly extracts key-value pairs and ignores comments/blank lines.
- Handles network errors and timeouts gracefully.

#### Implementation Notes
- WHOIS query is the input followed by CRLF: `"facebook.com\r\n"`.
- IANA typically returns a `refer` line indicating the registry: e.g., `whois:        whois.verisign-grs.com` or `refer:        whois.verisign-grs.com`.
- Responses are line-oriented, often ASCII/Latin-1; treat as bytes then decode with fallback.
- Some registries rate-limit; add small backoff if needed.

#### Example (abridged)
```
% IANA WHOIS server
% for more information on IANA, visit <http://www.iana.org>
% This query returned 1 object

whois.iana.org:        whois.verisign-grs.com

domain:       COM
organisation: VeriSign Global Registry Services
...
```

#### TODO
- [ ] Implement minimal TCP client for WHOIS over port 43
- [ ] Basic CLI: `ccwhois <domain|ip>`
- [ ] Parser for key-value lines; ignore comments/blank lines
- [ ] Follow `refer` chain for domains
- [ ] Add IP address handling (IANA → appropriate RIR)
- [ ] Error handling and simple retry/backoff
- [ ] Optional: RDAP support
