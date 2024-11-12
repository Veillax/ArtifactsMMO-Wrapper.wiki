# Changelog

## 1.1.4 (November 12, 2024)

**Patch**

* **Added**
  * **Characters subclass**
    * Added `api.character.get_logs` method

* **Updated**
  * **Actions subclass**
    * Updated `api.actions.bank_deposit_gold` to use `quantity` body key
    * Updated `api.actions.bank_withdraw_gold` to use `quantity` body key
    * Updated `api.actions.craft_item` to use `/actions/crafting` endpoint rather than `/actions/craft`