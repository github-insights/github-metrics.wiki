# Authorization
Authorization is done via a Github App which authorizes access to repositories on the organization that it is installed on.

Github supplies an RSA private key which needs to be used to sign a JWT with

``{
  "iss": "882159",
  "exp": 1714639080,
  "iat": 1714638420
}``