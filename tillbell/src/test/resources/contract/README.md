# Bridge contract

JSON Schemas (draft 2020-12) and examples of the Tillbell bridge contract, copied unchanged from
[tillbell-rails v0.1.1](https://github.com/pmakerhq/tillbell-rails/tree/v0.1.1/contract)
(commit `66f864f6a88a9b1de31d1cea13983b230059e0db`). The contract has not changed since commit
`38401d9980504ec4e11d65cdd149cee7e89a29c9` (pull request pmakerhq/tillbell-rails#10), where it
was first copied from.

The `externalOffer` schemas and examples (`externalOffer.*.json`) are newer: they were copied
from the tillbell-rails working tree that adds the `externalOffer` message, before its release.
Record the tillbell-rails release that ships them here once it is tagged.

The unit tests validate every reply the component builds against these schemas. To update the
contract, copy the `contract/` directory of a newer tillbell-rails release here and update the
version above.

The offer fields of `products` and `purchase` and the `redeemCode` message (`redeemCode.*.json`,
`*offer*` examples) are newer too: they were copied from the tillbell-rails working tree of
the promotional offers change, before its release. Record the release that ships them here
once it is tagged.
