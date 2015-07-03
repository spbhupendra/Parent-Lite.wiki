
**This not maintained**, find updated @ [Splashmath wiki](https://github.com/StudyPad/Web/wiki/Purchases-Parent-Lite)
=========================

<br><br><br>


Welcome to the Parent-Lite wiki!

v1.0.1 has AutoRenewable purchases.

# AutoRenewable purchases workflow:

Parent (**P1**) buys a pack and then apple sends a receipt(**R1**) in response to app, then app sends it to server using **API:saveStudentAndGradePurchasePath** (with apple_product_id and student_id)  

If we parse receipt on app, format is like **R1**: 
```
{  
    bid = "com.studypadinc.splashmath.parentApp";  
    bvrs = "1.1.2.0";  
    "expires-date" = 1434977226236;  
    "expires-date-formatted" = "2015-06-22 12:47:06 Etc/GMT";  
    "expires-date-formatted-pst" = "2015-06-22 05:47:06 America/Los_Angeles";  
    "item-id" = 999272947;  
    "original-purchase-date" = "2015-06-22 12:42:07 Etc/GMT";  
    "original-purchase-date-ms" = 1434976927490;  
    "original-purchase-date-pst" = "2015-06-22 05:42:07 America/Los_Angeles";  
    "**original-transaction-id**" = 1000000160313409;  
    "product-id" = "com.studypadinc.splashmath.parentApp.ar_tier_10";  
    "purchase-date" = "2015-06-22 12:42:06 Etc/GMT";  
    "purchase-date-ms" = 1434976926236;  
    "purchase-date-pst" = "2015-06-22 05:42:06 America/Los_Angeles";  
    quantity = 1;  
    "**transaction-id**" = 1000000160313409;  
    "unique-identifier" = 0049e47974f838c0d0f7593473d75b9f1d7278d9;  
    "unique-vendor-identifier" = "A82FBF52-40F5-44F3-AB2E-94F30662D481";  
    "web-order-line-item-id" = 1000000029990854;  
}  

```
 
### STEP-1: Creation of grade_accesses just after Purchase  

1. As we can see in above **R1**, there is **original_transaction_id** (**OT1**) and transaction_id(**T1**) for the purchase. So this **OT1** (**original_transaction_id**) remains same for every product of a single family for a particular apple_id.  
It never changes, even after expiration of product and renewing it again doesn't change it, only transaction_id changes in every receipt.  

2. This **original_transaction_id** helps in mapping of a particular student to respective product purchased.  

3. After sending Receipt (**R1**) to server, server verifies receipt with Apple Server if its valid or not. Apple send following response codes to server:  
  21000 - The App Store could not read the JSON object you provided.  
  21001 - Valid Receipt and renew subscription  
  21002 - The data in the receipt-data property was malformed or missing.  
  21003 - The receipt could not be authenticated.  
  21004 - The shared secret you provided does not match the shared secret on file for your account.  
          Only returned for iOS 6 style transaction receipts for auto-renewable subscriptions.  
  21005 - The receipt server is not currently available.  
  21006 - This receipt is valid but the subscription has expired. When this status code is returned to your server,  
                    the receipt data is also decoded and returned as part of the response.  
                    Only returned for iOS 6 style transaction receipts for auto-renewable subscriptions.  
  21007 - This receipt is from the test environment, but it was sent to the production environment for      verification. Send it to the test environment instead.  
  21008 - This receipt is from the production environment, but it was sent to the test environment for verification.  
Send it to the production environment instead.  

4. if code is 21001, then server creates a money transaction, and then grants grade_accesses to corresponding user.  

### STEP-2 Updation of grade_accesses after auto renewing of subscription 

In Parent Lite APP: On every app launch, we call **restoreCompletedTransactions** to request all receipts from AppleServer.  

1. We have one table called '**apple_payment_transactions**' (only in app, not on server). Save entry for every receipt we get from apple server with columns: **original_transaction_id**, **transaction_id**, **verified**. Also save the receipt data in UserDefaults with key: transaction_receipt_'**transaction_id**' and value as receipt data.

2. On every app launch, send all unverified receipts to server using API:**processApplePaymentReceiptPath**, and set verified column to yes in table '**apple_payment_transactions**' if server processes the receipt successfully.  

3. Other than this, sometimes we send receipts using old **API:saveStudentAndGradePurchasePath** too.

#### How server response to API: **processApplePaymentReceiptPath**

#### How server response to API: **saveStudentAndGradePurchasePath**


