# BetterEconomyAPI
BetterEconomyAPI can be used to make some checks easily.
## `com.alonsoaliaga.bettereconomy.api.BetterEconomyAPI`
## Available methods
### `boolean isMoneyItem(ItemStack itemStack)`
+ Returns if item is valid money item.
### `int getMoneyValue(ItemStack itemStack)`
+ Returns value of moneyitem. Returns -1 if item is not valid money item.
### `ItemStack createMoneyItem(@Nonnull String texture,@Nonnull String displayname, @Nonnull List<String> lore, int value)`
+ Returns new money item with current specifications.
### `ItemStack createMoneyItem(@Nonnull String texture, @Nonnull String displayname, @Nonnull List<String> lore, int value, int amount)`
+ Returns new money item with current specifications.
### `ItemStack createMoneyItem(@Nonnull Material material, int customModelData, @Nonnull String displayname, @Nonnull List<String> lore, int value)`
+ Returns new money item with current specifications.
### `ItemStack createMoneyItem(@Nonnull Material material, int customModelData, @Nonnull String displayname, @Nonnull List<String> lore, int value, int amount)`
+ Returns new money item with current specifications.
### `ItemStack createMoneyItem(@Nonnull Material material, @Nonnull String displayname, @Nonnull List<String> lore, int value)`
+ Returns new money item with current specifications.
### `ItemStack createMoneyItem(@Nonnull Material material, @Nonnull String displayname, @Nonnull List<String> lore, int value, int amount)`
+ Returns new money item with current specifications.
## Available events
### `MoneyWithdrawEvent`
+ When player withdraws money into items.
### `MoneyDepositEvent`
+ When player deposits money from items.