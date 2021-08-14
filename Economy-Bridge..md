#### The connection between the economy.

Get the bridge instance:
```JAVA
	EconomyProvision provision = EconomyProvision.getInstance();
```


Get a player's balance:
```JAVA
	public Optional<Double> balance(OfflinePlayer p);
```
Get a player's balance in a specific world:
```JAVA

	public Optional<Double> balance(OfflinePlayer p, String world);
```
Check if a player has a specific amount of money in their wallet:
```JAVA

	public Optional<Boolean> has(BigDecimal amount, OfflinePlayer p);
```
Check if a player has a specific amount of money in their wallet in a specific world:
```JAVA

	public Optional<Boolean> has(BigDecimal amount, OfflinePlayer p, String world);
```
Attempt depositing a specific amount into a player's wallet:
```JAVA

	public Optional<Boolean> deposit(BigDecimal amount, OfflinePlayer p);
```
Attempt depositing a specific amount into a player's wallet in a specific world:
```JAVA

	public Optional<Boolean> deposit(BigDecimal amount, OfflinePlayer p, String world);
```
Attempt withdrawing a specific amount from a player's wallet:
```JAVA

	public Optional<Boolean> withdraw(BigDecimal amount, OfflinePlayer p);
```
Attempt withdrawing a specific amount from a player's wallet in a specific world:
```JAVA

	public Optional<Boolean> withdraw(BigDecimal amount, OfflinePlayer p, String world);
```
Attempt getting the player's bank account balance:
```JAVA

	public Optional<Double> accountBalance(OfflinePlayer p);
```
Attempt getting the player's bank account balance in a specific world:
```JAVA

	public Optional<Double> accountBalance(OfflinePlayer p, String world);
```
Attempt checking if a player has a specific amount of money in their bank account:
```JAVA

	public Optional<Boolean> accountHas(BigDecimal amount, OfflinePlayer p);
```
Attempt checking if a player has a specific amount of money in their bank account in a specific world:
```JAVA

	public Optional<Boolean> accountHas(BigDecimal amount, OfflinePlayer p, String world);
```
Attempt depositing money into the players bank account:
```JAVA

	public Optional<Boolean> depositAccount(BigDecimal amount, OfflinePlayer p);
```
Attempt depositing money into the players bank account in a specific world:
```JAVA

	public Optional<Boolean> depositAccount(BigDecimal amount, OfflinePlayer p, String world);
```
Attempt withdrawing money from the players bank account:
```JAVA

	public Optional<Boolean> withdrawAccount(BigDecimal amount, OfflinePlayer p);
```
Attempt withdrawing money from the players bank account in a specific world:
```JAVA

	public Optional<Boolean> withdrawAccount(BigDecimal amount, OfflinePlayer p, String world);
```