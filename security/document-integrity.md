# Document integrity

Our document integrity design aims to detect unauthorized changes and preserve traceable versions.

A cryptographic digest can identify changes to exact document bytes. Authenticated manifests or signatures can provide additional evidence of provenance when verification keys and signing processes are trustworthy. Version records should associate documents with authorized business operations.

Verification should reject altered bytes, invalid signatures and mismatched versions. Integrity evidence does not establish government approval, legal validity or the truth of a document's contents. Production implementation remains pending verification.
