# ScavBot Privacy Policy

**Last Updated:** August 11, 2026

*Disclaimer: I am not a lawyer, and this document is not a legally binding contract. It is provided solely in good faith to comply with Discord's Developer Terms of Service and to explain transparently how ScavBot operates.*

ScavBot ("we", "us", or "our") operates as a Discord bot on a single/private community server. To comply with Discord's Developer Terms of Service and to ensure full transparency, Discord requires us to provide this Privacy Policy disclosing how we collect, use, and protect your information when you interact with ScavBot.

## 1. Information We Collect

ScavBot is designed to collect as little data as possible. We only store information necessary to provide the bot's features (such as the Scavenger Simulator and economy system). 

The data we may collect and store includes:
* **Discord User IDs:** Used to associate users with their in-game items, currency ("porls"), and reputation scores.
* **Discord Guild (Server) IDs:** Used to maintain server-specific configurations and global economy/inflation stats.
* **Basic Command Usage Stats:** We track the frequency of commands (e.g., how many times `porl` or `gift` is used globally) to manage the dynamic economy and inflation systems.

## 2. Privileged Gateway Intents

ScavBot utilizes specific Discord Privileged Intents to function properly:

**Message Content Intent:** This is strictly required for two purposes:
1. To read and execute text-based commands (e.g., `gift`).
2. To allow the ELIZA-style chatbot to read general chat and react to specific game-related keywords.
*Note: We do not log, store, or save raw message content. Message content is held in memory for a fraction of a second exclusively for regex evaluation and command processing, and is immediately discarded. **Absolutely none of your messages or personal information ever leaves the physical server hosting the bot. Your messages are never sent to third-party APIs or used to train machine learning/AI models.***

**Server Members Intent:** We use this to cache and read the roles assigned to server members. This allows the bot to securely verify permissions for custom commands and moderation actions. We do not store your server membership data, role history, or profile information off-platform.

## 3. How We Use Your Information

The information collected is used solely for the internal operation of the bot's features:
* Maintaining user inventories, balances, and reputation.
* Calculating server-wide economic inflation and bot personality states.
* Enforcing custom role, channel, and cooldown checks.

We do not sell, rent, or share your data with any third parties, advertisers, or external services. **All processing is done locally on our own hardware, and your data never leaves the server environment.** 

## 4. Data Storage and Retention

Data is stored locally on the server hosting the bot (via SQLite databases and JSON configuration files). All database tables include a `last_updated` timestamp to allow for data expiration and pruning of inactive users.

## 5. Your Rights, Data Deletion, and Opt-Out

You have the right to opt-out of bot interactions and have your data removed. Because ScavBot operates within a specific community, if you wish to have your data (such as your User ID and associated economy stats) completely wiped from the bot's database, you can easily do so by using the `contact` command within the server to submit your request, or by contacting the server administrator or the bot owner directly on Discord. 

## 6. Changes to This Policy

We may update this Privacy Policy from time to time if the bot's features change. We will notify the community of any significant changes.

## 7. Contact Us

If you have any questions or concerns about this Privacy Policy or ScavBot's data practices, please contact the bot owner directly via Discord.
