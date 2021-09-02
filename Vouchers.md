# PrestaShop Vouchers
## How to enable voucher payment method within Mollie plugin

PrestaShop v1.6, v1.7 +  
Mollie Plugin v4.1.0 +

#### PrestaShop Catalog > Attribute + Features > Features
1. Confirm that Voucher is present under Features, this should have been
   installed with the Plugin update
   
![step1](photos/step1.png)

![step2](photos/step2.png)
   
#### Mollie Module > Confirm “Vouchers” is present in list of payment methods
![step3](photos/step3.png)
   
#### Mollie Module > Vouchers
1. Enabled - YES
2. Method - Orders API must be used

### Bulk Selection of “Vouchers”
#### Mollie Module > Vouchers
1. Select Category - value will be applied to all products in your webshop  <br><br>
*If you choose NONE here, you can also assign “Vouchers” value to individual products  <br><br>
**If you choose ECO, but want a small amount of products assigned to MEAL, you can set MEAL on product level and MEAL will override the ECO setting on those select products
![step4](photos/step4.png)

### Product Level Selection of Vouchers
#### PrestaShop Catalog > Products
1. Leave the Mollie module and go to Catalog in PrestaShop back office
2. Select Products in menu
3. Select product you would like to add the voucher value to
4. Scroll down to Features
5. Add feature
6. Select Voucher from dropdown menu
7. From Pre-defined value menu select ECO, GIFT, or MEAL
8. Save

PrestaShop 1.7

![step5](photos/step5.png)

 PrestaShop 1.6 (slightly different flow from above)

![step6](photos/step6.png)
