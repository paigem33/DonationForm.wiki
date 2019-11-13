# Adding Stripe to Moqui with the Stripe Component

1. The first thing you need to do is create a Stripe account, you can do that [here](https://stripe.com/payments/checkout)
    * Make sure that you verify a phone number on the account - ***it will not work without it***. Do this by going to your dashboard and clicking on the 'settings' tab at the bottom of the menu at the left side of the screen. On the 'settings' screen, click on 'Account information' under 'Business settings'. Follow the steps to verify your phone number in the top section of that page. TODO: add images 

2. Next, you need to add [this](https://github.com/akasiri/mantle-stripe) repo to Moqui.
    * I would recommend doing this by copying the ***clone*** link and cloning the repo into your `component` directory. 

3. Now that you have the component and a Stripe account, go to Stripe and find your ***secret key***. Then, go into your `data` folder of the Stripe component and change the value on the secretKey attribute of the `<Stripe.PaymentGatewayStripe />` found inside the `StripeDemoData.xml` file.