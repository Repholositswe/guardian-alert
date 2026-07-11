# 🛡️ Guardian Alert - Emergency Notification System

## About This Project

Guardian Alert is a web based emergency notification system designed to help users quickly send emergency information when help is needed.

The webpage provides a simple emergency form where users can enter details about a situation, including the emergency type, their name, phone number, location, and a message explaining what is happening.

The main purpose of this project is to create a quick and easy way to communicate emergency situations and notify the right person as soon as possible.

## Telegram Bot Integration

This project is connected to a Telegram bot created using **BotFather**.

The webpage uses the **Telegram Bot API** to send emergency alerts directly to Telegram. When the user clicks the emergency alert button, the information entered on the webpage is collected and sent through the bot.

The Telegram message contains important details such as:

* Emergency type
* Name
* Phone number
* Location
* Emergency message
* Time of the alert

The Telegram bot uses a unique authentication token provided by BotFather to securely communicate with Telegram. The token works as a private key that allows the application to send messages through the Telegram API.

## Technologies Used

* HTML
* CSS
* JavaScript
* Telegram Bot API
  

