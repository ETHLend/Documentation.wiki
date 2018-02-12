To place a loan request follow these steps:

1. Press "New Loan Request" link from the menu

2. Select Either ETH or USD as a base currency and press "Create"

ETH = You will place a loan in plain ETH currency (borrow 1 ETH, repay 1 ETH + premium)

USD = You will peg the loan to the USD currency to avoid volatility (borrow 100 USD worth of ETH and repay 100 USD worth of ETH + premium). Here you might pay less or more ETH depending on the ETH value against USD.

Which one shoud I choose? If you are repaying the ETH with ETH earned income, ETH might be the choice. On the other hand, if you are spending in real life and repaying your loan with real life (FIAT) earned income, USD might suit you better.

3. Upon pressing, MetaMask should popup (if not wait a while and try once more). You can adjust the Gas Price depending how quickly you want the transaction to be confirmed (Setting below 5 Gwei might not work depending on the Ethereum network traffic). Press "Submit". Deployment fee is deducted from the transaction. It might take from 15 seconds to few minutes for the transaction to be mined, you should be redirected and receive a notification in your browser upon completion.

4. After creating the loan request, you need to set the data:

Token = Select the token you want to use as a collateral (you must have this token some wallet you have access to)
Token amount = Select the amount of tokens you want to pledge as a collateral (the more you use the more ETH you are able to borrow)
Installment count = Select the frequency of installments (for example: 2 counts means you pay the loan back in 2 parts)
Installment periods = select the days you want to have between payments (for example: 7 days means that you pay and installment every seventh day)
Amount = Select the amount you want to borrow (You can only borrow 67% of the token collateral value)
Premium = Propose the percentage (%) you want to pay as an interest (Mind that the more you offer the more likely the loan will get funded) for **the whole loan period**.

After the data is set, press Set Data and confirm with MetaMask (You can adjust the Gas Price - Gwei for your needs).

5. Send tokens to the loan agreement. As per instructions on the loan page, send the amount of tokens you specified to the loan agreement from any wallet you have these tokens. After sending and when the transaction is mined, refresh the page. The loan should be in "Waiting for Lender" stage.

Failure to comply with an instalment on time, the borrower must repay an additional 5% of the installment amount as a penalty to the lender.

Failure to pay the loan, the lender can claim the collateral tokens to receive the tokens to sell them in the exchange. See wiki page: Claiming tokens upon Default.

**Mind that if the value of the collateral drops 100% or less of the original loan amount (upon you set on set data), the lender has the option to claim the tokens (collateral calling). If your token is highly volatile and the loan period is long, you could mitigate the risk by asking less than 67% of the collateral value, for example asking 40-60% of the collateral value.**

Congratulations! Your loan is currently waiting to be funded :)
