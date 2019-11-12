# Adding Stripe to Moqui with the Stripe Component

1. The first thing you need to do is create a Stipe account, you can do that [here](https://stripe.com/payments/checkout)

2. Next, you need to add [this](https://github.com/akasiri/mantle-stripe) repo to Moqui.
    * I would recommend doing this by copying the ***clone*** link and cloning the repo into your `component` directory. 

3. Now that you have the component and a Stripe account, go to Stripe and find your ***secret key***. Then, go into your `data` folder of the Stripe component and change the value on the secretKey attribute of the `<Stripe.PaymentGatewayStripe />` found inside the `StripeDemoData.xml` file.