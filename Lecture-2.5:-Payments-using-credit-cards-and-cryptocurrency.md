Accepting payments is a key success factor for any e-commerce application. Choosing the right service that balances security, ease of integration, cost and widespread availability is a challenging decision.
This framework selected Stripe as its primary payment service and integrates it seamlessly at its core. For Cryptocurrency, this framework uses Coinbase.

# Stripe

## Setting up a Stripe
In order to accept payments through this framework, a Stripe account needs to be created.

> Open a free account with Stripe [here](https://stripe.com/)

Once you open an account, Stripe provides you with a pair of local and production keys.
You can get these keys from the [Developers section](https://dashboard.stripe.com/apikeys)

## Configuring .env
Stripe provides a pair of a `Publishable Key` and a `Secret Key` for a production environment and another one for a test environment.
In the framework `.env` file, you need to provide these keys:
```php
PAY_PUBLIC_KEY_TEST= // <Publishable Key for Test Data>
PAY_PRIVATE_KEY_TEST= // <Secret Key for Test Data>
PAY_PUBLIC_KEY_PRODUCTION= // <Publishable Key for Production>
PAY_PRIVATE_KEY_PRODUCTION= // <Secret Key for Production>
```
You need to make sure that in the `.env` of the development machine you set `APP_ENV=local` and on the production machine you set `APP_ENV=production`.

## Test Data
Stripe provides test credit cards to test the payment gateway on a development machine. The test credit card can only be used with the Test Data pair of keys.
+ **credit card number:** `4242 4242 4242 4242`
+ **expiry year:** `any year in the future`
+ **expiry month:** `any month`
+ **CVC:** `any combination of 3 or 4 numbers`

## Creating a Payment
Creating a payment in this framework is quick and easy. The payment can be handled from the context of a `Controller`. To illustrate this, let's assume that we created a `view` that has a form containing the `card number`, the `expiry year`, the `expiry month` and the `CVC`. 

In order to process the payment, a payment controller needs to be created to receive the posted card values and  to create a Stripe transaction:
1. Activate the payment in the `Controller`
```php
use Caligrafy\Controller;

class PaymentController extends Controller {
    
    public function index()
    {
        // Activate Stripe Payment
        $this->activatePayment();
    }
    
}
```

2. Get the card inputs from the form
```php
use Caligrafy\Controller;

class PaymentController extends Controller {
    
    public function index()
    {
        // Activate Stripe Payment
        $this->activatePayment();
        
        // Create a card object from the posted information
        $parameters = $this->request->parameters(); // fetches the inputs from the form
        $card = [
            'card' => array(
            'number' => $parameters['number'], 
            'exp_month' => $parameters['exp_month'], 
            'exp_year' => $parameters['exp_year'],
            'cvc' => $parameters['cvc']) 
        ];
    }
    
}
```
3. Create a payment transaction
```php
use Caligrafy\Controller;

class PaymentController extends Controller {
    
    public function index()
    {
        // Activate Stripe Payment
        $this->activatePayment();
        
        // Create a card object from the posted information
        $parameters = $this->request->parameters(); // fetches the inputs from the form
        $card = [
            'card' => array(
            'number' => $parameters['number'], 
            'exp_month' => $parameters['exp_month'], 
            'exp_year' => $parameters['exp_year'],
            'cvc' => $parameters['cvc']) 
        ];
        
        // Create a payment transaction
        $this->payment->createTransaction(1000, 'USD', $card);
    }
}

```

And that's it, you can verify in the Test Data Dashboard on Stripe that the charge was submitted.

## Payment Methods
This framework uses one and only one method to execute payments through Stripe. 
```php
public function createTransaction($amount, $currency, $card, $receipt_email = null, $metadata = null, $description = '')
```
+ **`$amount`:** This is the amount in *cents*
+ **`$currency`:** This is the currency string. For example `USD`
+ **`$card`:** This is an array that represents a credit cards, bank account or pii as described in the [Stripe Documentation](https://stripe.com/docs/api/tokens/create_card?lang=php).
+ **`$receipt_email`:**  This is the customer's email. When defined an automatic email will be sent if the email settings in your stripe allow for sending receipts.
+ **`$metadata`:** This is an array that represents any additional metadata that you would want to append to the transaction
+ **`$description`:** This is a text description that can be appended to the transaction

# Cryptocurrency

Caligrafy uses Coinbase as a gateway for accepting cryptocurrency.

## Setting up Coinbase

In order to accept crytocurrency payments through this framework, a Coinbase account needs to be created.

> Open a free account with Coinbase Commerce [here](https://commerce.coinbase.com/)

Once you open an account, Coinbase Commerce provides you with an API key.
You can get this key from the [User Settings](https://commerce.coinbase.com/dashboard/settings)

## Configuring .env
Coinbase Commerce provides API Keys. In the framework `.env` file, you need to provide this API Key:
```php
CRYPTO_PAY_KEY= // <API Key>

```

## Creating a Payment
Creating a cryptocurrency payment in this framework is quick and easy. The payment can be handled from the context of a `Controller`. 

In order accept cryptocurrencies, a charge needs to be created from the controller and the resulting Coinbase checkout URL (that is the url that provides an out-of-the-box checkout user interface) needs to be passed to the view.

1. Create a cryptocurrency charge transaction

```php
use Caligrafy\Controller;
use Caligrafy\CryptoPayment;

class PaymentController extends Controller {
    
    public function index()
    {
        // Activate Coinbase Commerce Payment
        $crypto = new CryptoPayment();
        
        // Create a payment transaction
        $transaction = $crypto->createTransaction(10, 'USD', array('name' => 'Product Name', 'description' => 'description goes here'));
        
        return view('<name of view>', array('cryptourl' => $transaction->hosted_url));
    }
}

```
2. Add a Cryptocurrency Button

Caligrafy provides a ready-to-use checkout button. The module can be found in `default/modules/cryptopayment.pug`.
This module can be changed, personalized to the need and should be included in any `view` that you create by adding the following line:

```pug
include path-to-module/cryptopayment
```

And that's it, you can create a route and test it out.

## Coinbase Commerce Methods
This framework provides several methods to interface with the Coinbase Commerce API.

```php
public function createTransaction($amount, $currency, $charge, $metadata = array(), $redirectUrl = '', $cancelUrl = '')
public function cancelTransaction($id)
public function getCharges()
public function getCharge($chargeId) // retrieves the charge by id
public function getChargeStatus($chargeId) // Gets the latest status on the charge
```
