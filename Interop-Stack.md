The end-to-end job of building a "Health Card" ecosystem requires several key components. There are diverse standards for each, and for any given standard there a number of implementation decision to lock down if we expect to see interoperability. Here's a quick list:

1. **Trust Framework** (e.g., how to tell who is/was a valid issuer)
2. Protocols for **obtaining credentials** (e.g., how to retrieve and store a VC)
3. Protocols for **requesting and presenting** VCs
4. **Data models for claims** within a VC (e.g., what lab test was performed, or what immunization was administered)
5. Protocols for **signing and verifying** VCs (e.g., discovery methods for keys; binding keys to domains; cryptographic algorithms; revocation)
