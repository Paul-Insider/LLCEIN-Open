# Cryptographic standards

Our design favors established, reviewed cryptographic primitives and maintained libraries rather than custom cryptography.

## Intended controls

- Authenticated encryption, such as AES-256-GCM, for sensitive stored data where appropriate; unique nonces and authenticated context are essential.
- Salted Argon2id password hashing with parameters reviewed against current hardware and guidance.
- SHA-256 for document digests and high-entropy token verification; hashing is not encryption.
- Digital signatures, such as Ed25519, for authenticated integrity manifests where required.
- Protected key storage, separation of duties, rotation and revocation planning.

## Verification

Review algorithm selection, key lifecycle, failure handling and test vectors. Encryption does not replace access control, and a digest alone does not establish authenticity. These are design objectives, not verified production controls.
