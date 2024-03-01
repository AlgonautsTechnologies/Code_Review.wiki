# EXTERNAL TASKS FOR EXECUTIONS-:

## TITLE-: MAIL TEMPLATES

## SOURCE-: Stallion/Accounts/MailTemplates

## Description-:
1. All the Content that is being displayed on the mails is being published by this source.
2. Files like NoTradesMail and Positions Files are present.
3. This is an automated import source, which helps to display content in the mail that are scheduled on daily basis for all trading days.

## TITLE -: AUTOMATED CLIENT EXECUTION

## SOURCE-: Stallion/Accounts/Execution.py

## Description-:
1. Execution for all clients is being done by Client Execution Class which needs access_tokens, api_root, client_id and account_id.
2. Access Tokens is needed for login and log out from the accounts, for login we need SecretKey, AppKey with the help of Web API and for log out we use authorization token.
3. To Place an Order we need to change the limit price, for that we use get_limit_price method, if the trade execution fails we use modify_limit_order_price.
4. For Placing Orders we use place_order method that takes Json as an input for set of key-value pair required to place a order.
5. There are 3 methods for Checking the status of order placed or not that are, order_details, portfolio_details, check_placed_orders.
6. If any order is PENDING status the method place_pending_trades is being used.
7. Trade Executor Class calls all the method in the execution class, for all the schedules placed and places the orders accordingly.



 
