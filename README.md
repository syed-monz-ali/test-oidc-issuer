# Test OIDC Issuer
Hosted test token issuer - Public OIDC discovery and key file test examples for testing token validation and federated credentials. No secrets.

A key pair is required to test the OIDC token flow. Generate a private key locally first, derive the public key from it to build a JWKS file and host that file so that relying services can validate OIDC tokens agains this issuer.
