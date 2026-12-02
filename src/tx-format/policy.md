# Policy

```c++
// index using powers of 2 for efficient bitmasking
enum PolicyType : uint32 {
    Tip = 1,
    WitnessLimit = 2,
    Maturity = 4,
    MaxFee = 8,
    Expiration = 16,
    Owner = 32,
    FeeAsset = 64,
}
```

| name   | type                                                                              | description  |
|--------|-----------------------------------------------------------------------------------|--------------|
| `data` | One of [`Tip`](#tip), [`WitnessLimit`](#witnesslimit), [`Maturity`](#maturity), [`MaxFee`](#maxfee), [`Expiration`](#expiration), [`Owner`](#owner) or [`FeeAsset`](#feeasset) | Policy data. |

## `Tip`

| name       | type     | description                                                                                   |
|------------|----------|-----------------------------------------------------------------------------------------------|
| `tip` | `uint64` | Additional, optional fee in the smallest units of the fee asset to incentivize block producer to include transaction |

## `WitnessLimit`

| name           | type     | description                                                    |
|----------------|----------|----------------------------------------------------------------|
| `witnessLimit` | `uint64` | The maximum amount of witness data allowed for the transaction |

Given helper `len()` that returns the number of bytes of a field.

Transaction is invalid if:

- `len(tx.witnesses) > witnessLimit`

## `Maturity`

| name       | type     | description                              |
|------------|----------|------------------------------------------|
| `maturity` | `uint32` | Block until which the transaction cannot be included. |

Transaction is invalid if:

- `blockheight() < maturity`

## `Expiration`

| name         | type     | description                              |
|--------------|----------|------------------------------------------|
| `expiration` | `uint32` | Block after which the transaction cannot be included. |

Transaction is invalid if:

- `blockheight() > expiration`

## `MaxFee`

| name      | type     | description                                                                                                                                                           |
|-----------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `max_fee` | `uint64` | Required policy to specify the maximum fee payable by this transaction in the smallest units of the fee asset. This is used to check transactions before the actual `gas_price` is known. |

Transaction is invalid if:

- `max_fee > sum_inputs(tx, feeAssetId) - sum_outputs(tx, feeAssetId)`
- `max_fee < maxFee(tx, feeAssetId, gasPrice)`

## `Owner`

| name    | type     | description                                              |
|---------|----------|----------------------------------------------------------|
| `owner` | `uint64` | Index of the transaction input that we nominate as owner |

Transaction is invalid if:

- `owner >= inputs.len()`
- `inputs[owner] != InputType::Message && inputs[owner] != InputType::Coin` (must point to an input type that supports ownership)

## `FeeAsset`

| name          | type     | description                              |
|---------------|----------|------------------------------------------|
| `outputIndex` | `uint64` | Zero-based index of the fee asset Change output. |

When bit 6 of `policyTypes` is set, encode one word for `outputIndex` in ascending policy-bit order. A transaction is invalid if the index is outside its outputs or the selected output is not an [`OutputChange`](./output.md#outputchange). Its `asset_id` is the transaction's `feeAssetId`. When the bit is clear, omit the word and use `BASE_ASSET_ID` as `feeAssetId`.

A Script can select any asset that satisfies the existing input and Change output rules. Create, Upgrade, Upload and Blob retain their base-asset restrictions. Selecting a base-asset Change output denominates the fee in the base asset.
