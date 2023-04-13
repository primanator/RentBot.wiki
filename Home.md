# Project Wiki

## Table of Contents

1. [Project Overview](#project-overview)
2. [Prerequisites](#prerequisites)
3. [Azure Functions Setup](#azure-functions-setup)
4. [Telegram Webhook Setup](#telegram-webhook-setup)
5. [Project Structure](#project-structure)
6. [Deployment](#deployment)
7. [Configuration](#configuration)
8. [Testing](#testing)
9. [Security](#security)
10. [Further Resources](#further-resources)

## Project Overview

This project is a rental bot built using .NET Core and Azure Functions to handle incoming requests from a Telegram webhook. The bot assists users in finding rental property from Airbnb, communicating with property owner and exploring property heighborhood. The open-source Telegram.Bot library is utilized as a .NET client for communicating with users via the Telegram API. Additionally, Azure Blob Storage is employed to store property photos securely and efficiently.

The serverless architecture of Azure Functions enables the rental bot to scale automatically, ensuring smooth operation even during periods of high demand. This solution provides a cost-effective and easily maintainable platform for managing the rental process.

## Prerequisites

Before starting with the project, ensure you have the following tools, accounts, and software:

- Visual Studio 2019 or later with the Azure Functions extension for .NET Core development
- Azure Functions Core Tools for local testing and deployment
- Microsoft Azure account to host the Azure Functions and Azure Blob Storage services
- Telegram account for bot creation and management
- Telegram Bot API token obtained from BotFather
- Postman for testing webhook requests and responses
- [Telegram.Bot](https://github.com/TelegramBots/telegram.bot) library for .NET, an open-source Telegram bot client

## Azure Functions Setup

1. Install the required tools and create an Azure Functions project in Visual Studio.
2. Select an `HTTP Post` trigger to receive webhook requests from the Telegram API. Set the authorization level to `Function` for added security.
3. Set up an Azure Blob Storage account in the Azure Portal, and create a container to store the property photos.
4. Configure the Azure Functions project to use the Blob Storage connection string and container details by setting `"STORAGE_CONNECTION_STR"` and `"CONTAINER_NAME"` values in configuration.
5. When setting up the Telegram webhook using the `setWebhook` method, include the Azure Function URL with the function key as a secret in the `url` parameter.
7. Set `"BOT_SECRET"` configuration value for Telegram bot client.

## Telegram Webhook Setup

1. Create a new Telegram bot using the BotFather and obtain the bot token.
2. Set up the webhook by calling the 'setWebhook' method of the Telegram API with the desired webhook URL.
3. Verify the webhook configuration and ensure it's working properly.

To set up and manage the webhook using Postman, you can make the following requests:

- **Set up webhook**: Send a POST request to `https://api.telegram.org/bot<YourBotToken>/setWebhook`, replacing `<YourBotToken>` with your bot's HTTP API token. The message body should be a raw JSON object containing the following properties:
  - `url`: The Azure Function URL with token.
  - `allowed_updates`: An array of message types the function should receive.
  - `drop_pending_updates`: Set to `true` or `false` to drop or keep pending updates.

- **Get webhook information**: Send a POST request to `https://api.telegram.org/bot<YourBotToken>/getWebhookInfo` with an empty body to view the current webhook state.

- **Delete webhook**: Send a POST request to `https://api.telegram.org/bot<YourBotToken>/deleteWebhook` with an empty body to delete the existing webhook.

For more information on these methods, refer to the [official Telegram API documentation](https://core.telegram.org/bots/api#setwebhook).

## Project Structure
![image](https://user-images.githubusercontent.com/14960924/231897036-ae587c0f-e964-419a-894e-ef20eff1b789.png)
![image](https://user-images.githubusercontent.com/14960924/231902202-a425714b-05a2-4139-a0aa-f921a3489609.png)

The structure of the project can be summarized as follows:

1. **TelegramRequestHandler**: This class is responsible for processing the incoming messages from users and dispatching them to the appropriate methods based on the command received. It contains the `HandleRequestAsync` method that uses the `LinkedCommand` structure to execute the right command method.

2. **Methods for handling commands**: These methods are defined in the `TelegramRequestHandler` class and are responsible for executing different user commands, such as providing information about places, food options, and directions. Each method is asynchronous and interacts with the Telegram API to send messages, chat actions, or locations to the user.

3. **Constants**:
    - `Messages`: A static class containing constants related to command messages. They make the code more readable and maintainable by avoiding the use of hardcoded strings throughout the project.
    - `Emojis`: A static class containing constants for various emojis used in the project. This makes it easier to use and maintain emojis within the codebase.

4. **Command Interfaces and Classes**:
    - `ILinkedCommand`: An interface that defines the structure of linked commands. It includes properties such as `CommandMessage`, `ChildCommands`, `Function`, and `Fallback`. Where `Function` is responsible for actual action via bot client and `Fallback` for interacting with user after main action is executed.
    - `LinkedCommand`: A class that implements the `ILinkedCommand` interface, providing a concrete implementation for handling and linking commands.

### Algorithms for setting up linked command structure

The linked command structure is created by initializing `LinkedCommand` objects and assigning them as `ChildCommands` of their parent commands. This creates a hierarchical structure that allows for easy traversal and execution of commands based on user input.

Here's a step-by-step explanation of how the linked command structure is set up:

1. Initialize the root command with the `/start` message as its `CommandMessage`. This command will be the starting point of the command hierarchy.
2. Create new `LinkedCommand` objects for each command the bot supports. For example, a command for showing places can be created using the `Messages.Places` constant as the `CommandMessage`.
3. Assign the appropriate methods to the `Function` and `Fallback` properties of each `LinkedCommand` object. These methods should be defined in the `TelegramRequestHandler` class and handle the user's command or fallback scenario, respectively.
4. Add the created `LinkedCommand` objects as `ChildCommands` to their respective parent commands. For example, if the `/start` command should lead to the "places" command, add the "places" `LinkedCommand` object to the `ChildCommands` list of the `/start` command.

By following this approach, you can easily extend the command structure by adding new `LinkedCommand` objects with the appropriate parent-child relationships and associated methods for handling the commands.

## Deployment

1. Build the project in Visual Studio.
2. Publish the project to your Azure Functions account.
3. Configure continuous integration and delivery (CI/CD) pipelines if desired.

## Configuration

- Set up environment variables and connection strings for your project, such as the Telegram Bot API token `"BOT_SECRET"` configuration value.
- Blob Storage connection string `"STORAGE_CONNECTION_STR"`.
- Container details by setting and `"CONTAINER_NAME"` value in configuration.
- Configure any other settings required for the project to run correctly.

## Testing

- Test the project locally using Azure Functions Core Tools.
- Test the webhook using tools like Postman or by interacting with the Telegram bot.
- It is a preferred way to introduce your new code by covering it with Unit tests.
- Performance and integration testing - at will.

## Security

- Secure your Azure Functions by following best practices for authentication and authorization.
- Protect sensitive information by using environment variables and Azure Key Vault.

## Further Resources

- [Azure Functions documentation](https://docs.microsoft.com/en-us/azure/azure-functions/)
- [Telegram Bot API documentation](https://core.telegram.org/bots/api)
