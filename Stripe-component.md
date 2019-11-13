# Adding Stripe to Moqui with the Stripe Component

1. The first thing you need to do is create a Stripe account, you can do that [here](https://stripe.com/payments/checkout)
    * Make sure that you verify a phone number on the account - ***it will not work without it***. Do this by going to your dashboard and clicking on the 'settings' tab at the bottom of the menu at the left side of the screen. On the 'settings' screen, click on 'Account information' under 'Business settings'. Follow the steps to verify your phone number in the top section of that page. TODO: add images 

2. Next, you need to add [this](https://github.com/akasiri/mantle-stripe) repo to Moqui.
    * I would recommend doing this by copying the ***clone*** link and cloning the repo into your `component` directory. 

3. Now that you have the component and a Stripe account, go to Stripe and find your ***secret key***. Then, go into your `data` folder of the Stripe component and change the value on the secretKey attribute of the `<Stripe.PaymentGatewayStripe />` found inside the `StripeDemoData.xml` file.

4. Now let's make sure we have the required fields in our form to give Stripe the information it needs. In this example, we are creating a person, storing party contact info, creating a credit card and payment in addition to the Stripe service. Our HTML form looks like this:

```
<form action="/apps/DonationForm/DonateForm/createPerson" method="post">
  <#--  Person info  -->
  <label for="firstName">First Name*</label>
  <input required type="text" id="firstName" name="firstName">
  <label for="middleName">M.I.</label>
  <input type="text" id="middleName" name="middleName">
  <label for="lastName">Last Name*</label>
  <input required type="text" id="lastName" name="lastName">
  <#--  Contact info  -->
  <label for="emailAddress">Email*</label>
  <input required type="email" id="emailAddress" name="emailAddress" pattern="^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}$" title="example@email.com">
  <label for="contactNumber">Phone Number*</label>
  <input required type="tel" id="contactNumber" name="contactNumber" pattern="^[2-9]\d{2}-\d{3}-\d{4}$" title="123-345-67890">
  <label for="address1">Residential Address*</label>
  <input required type="text" id="address1" name="address1">
  <label for="unitNumber">Apt #</label>
  <input type="text" id="unitNumber" name="unitNumber">
  <label for="postalCode">Zip Code*</label>
  <input required type="text" id="postalCode" name="postalCode" pattern="^[0-9]{5}(?:-[0-9]{4})?$" title="12345 or 12345-1234">
  <label for="city">City*</label>
  <input required type="text" id="city" name="city">
 <label for="stateProvinceGeoId">State</label>
    <select required id="stateProvinceGeoId"  name="stateProvinceGeoId">
      <option class="blank label"></option>
      <option value="USA_AL" class="state">Alabama</option>
    </select>
  <#--  Card Info  -->
  <label for="amount">Amount*</label>
  <input required type="text" id="amount" name="amount" pattern="^(\d*\.)?\d+$" title="50.00">
  <label for="cardNumber">Card Number*</label>
  <input required type="text" id="cardNumber" name="cardNumber" pattern="4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13}|3(?:0[0-5]|[68][0-9])[0-9]{11}|6(?:011|5[0-9]{2})[0-9]{12}|(?:2131|1800|35\d{3})\d{11}" title="16 digit card number, no separators">
  <label for="expireMonth">Expire Month*</label>
  <input required type="text" id="expireMonth" name="expireMonth" pattern="^(0[1-9]|1[012])$" title="Two digit month">
  <label for="expireYear">Expire Year*</label>
  <input required type="text" id="expireYear" name="expireYear" pattern="^[0-9]{4}$" title="Four digit year">
  <label for="cardSecurityCode">Security Code*</label>
  <input required type="text" id="cardSecurityCode" name="cardSecurityCode" pattern="^[0-9]{3}$" title="Three digit code">
  <button type="submit">Create account</button>
  </form> 
```

* There are obviously more options under the `state` drop down that have been removed for space.
* The `pattern` and `title` attributes are client-side validation and are not necessary for the form's functionality. 
* In this example, we are getting the expiration date by having the user enter the month and year in two separate fields. This is not the only way to do this - you can also use a drop down menu for each field instead of input fields, or you could have the user enter the date in one field. It is important to note that not matter how to handle the expiration date, it needs to be in the ***mm/yyyy*** format, with the slash, in order for Stripe to accept it.  

5. Now that we have our form, let's go into our services and make sure we have what we need. 