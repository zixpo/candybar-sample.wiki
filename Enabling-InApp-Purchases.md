- Open `AndroidManifest.xml`, search for this line
```xml
<uses-permission android:name="com.android.vending.BILLING" />
```
- If found it's fine, if not then add this line to your `AndroidManifest.xml`
- Upload and publish your app (you can publish your app in Beta) to Google Play to get access to InApp Products.
- Open Play Developer Console. Open your app.
- Go to
  - `Development tools > Services & APIs` (if you are using old Play Console)
  - `Monetisation setup` (if you are using new Play Console)
- Then you can find your license key there, it looks like `MIIBIjANBgkqhki.....`
- Go to `Licenese.java`, You can Find Line Like this
```java
private static final String LICENSE_KEY = "YOUR LICENSE KEY";
```
- Replace `YOUR LICENSE KEY` with your license key which you got from Play Console

### Enabling Premium Request
- Open `res/values/dashboard_configuration.xml`, find this line
```xml
<bool name="enable_premium_request">true</bool>
```
or this
```xml
<bool name="enable_premium_request">false</bool>
```
replace it with
```xml
<bool name="enable_premium_request">true</bool>
```
- Open Play Console. Open your app
- Go to
  - `Store Presence > Managed Products` (if you are using old Play Console)
  - `Products > In-app products` (if you are using new Play Console)
- Click "CREATE MANAGED PRODUCT" or "Create product"
- Fill up that form. You can make Product ID like `com.myname.myapp.myproductname`
- Copy Product ID
- Now Open `License.java` and find this lines
```java
private static final InAppBilling[] PREMIUM_REQUEST_PRODUCTS = new InAppBilling[]{
            new InAppBilling("your.product.id", 1),
            new InAppBilling("your.product.id", 2),
            new InAppBilling("your.product.id", 3),
            new InAppBilling("your.product.id", 4)
};
```
Now add your products to it. It forms like
```java
new InAppBilling("Product_ID", NUMBER_OF_ICONS)
```
So, If your Product ID is `com.myname.myapp.myproductname1` and if user buys that product they can Premium Request 5 Icons, then you will add
```java
new InAppBilling("com.myname.myapp.myproductname1", 5)
```
Add More Products if you want, It may look like this
```java
private static final InAppBilling[] PREMIUM_REQUEST_PRODUCTS = new InAppBilling[]{
            new InAppBilling("com.myname.myapp.myproductname1", 4),
            new InAppBilling("com.myname.myapp.myproductname1", 9),
            new InAppBilling("com.myname.myapp.myproductname1", 12)
};
```
- You have successfully set Premium Icon Request up.

### Enabling Donations
It's almost like Premium Icon Request's Setup
- Open `res/values/dashboard_configuration.xml`, find this line
```xml
<bool name="enable_donation">true</bool>
```
or this
```xml
<bool name="enable_donation">false</bool>
```
replace it with
```xml
<bool name="enable_donation">true</bool>
```
- Open Play Console. Open Your App
- Go to
  - `Store Presence > Managed Products` (if you are using old Play Console)
  - `Products > In-app products` (if you are using new Play Console)
- Click "CREATE MANAGED PRODUCT" or "Create product"
- Fill up that form. You can make Product ID like `com.myname.myapp.myproductname`
- Copy Product ID
- Now Open `License.java` and find this lines
```java
private static final InAppBilling[] DONATION_PRODUCT = new InAppBilling[]{
            new InAppBilling("your.product.id"),
            new InAppBilling("your.product.id"),
            new InAppBilling("your.product.id"),
            new InAppBilling("your.product.id")
};
```
Now add your products to it. It forms like
```java
new InAppBilling("Product_ID")
```
So, If your Product ID is `com.myname.myapp.mydonationproduct1`, then you will add
```java
new InAppBilling("com.myname.myapp.mydonationproduct1")
```
Add More Donation Products if you want, It may look like this
```java
private static final InAppBilling[] DONATION_PRODUCT = new InAppBilling[]{
            new InAppBilling("com.myname.myapp.mydonationproduct1"),
            new InAppBilling("com.myname.myapp.mydonationproduct2"),
            new InAppBilling("com.myname.myapp.mydonationproduct3"),
            new InAppBilling("com.myname.myapp.mydonationproduct4")
};
```
- You have Successfully set Donations up.
