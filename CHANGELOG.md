# @cryptoapis-io/mcp-x402-accept

## 0.1.2

### Patch Changes

- x402 fees are paid from the Crypto Balance: x402_pay and x402_pay_tool report the buyer /authorize refusal reason, status and detail (for example a Crypto Balance too low for the fee), and the texts describe the Crypto Balance fees. mcp-x402-accept: status note wording.

## 0.1.1

### Patch Changes

- ff80ffb: Ship `server.json` in the published package.

  0.1.0 was published with `files: ["dist","LICENSE"]`, so its `server.json` never reached the npm
  tarball. The MCP Registry reads that file, and every sibling package includes it — without it the
  registry entry cannot be published from the package at all.
