An appointments/bookings customer cost is to be calculated through three calculations, a package a coupon and a surcharge. 
With the following process:

1. Taking the PreTax Cost from Package.
2. Deduct any discounts through applied coupons.
3. Apply Applicable Surcharges.
4. Add on tax use the rate supplied with the package. 

The final value is known as the customer cost.

### Packages
Each appointment will have only one package I expected that these extension users will style their own package landing pages. Where only going to store then a pre-tax cost and a tax rate and identifier name and a short description.

We recognize that a Package cost can change over time an so an appointment will store the package cost at the time it was assigned and these prices will be editable by the users to allow per appointment pricing.

### Coupons
These coupons are our method to provide sale time discounts. I will support two type of coupons one with a fixed discount e.g 10 dollars off and a variable discount based on percentage, e.g 50% off. 

A coupons settings can change over time the values used at the time of appointment will be saved and can be edited by the user to provide custom discounts. 

A coupon will also have an optional applicability date range (Based on creation date) to allow the offering of limited time discounts, these dates will not be stored with the appointment (assume it must been valid at the time of appointment creation). 

Each coupon will have a coupon code a name and a short description. A coupon will only be applied to a package pre tax cost.

### Surcharges.
This surcharge are used to increase the cost of the appointment based on some appointment creation time criteria, we support booking date criteria to allow increase in cost on for example weekends, public holidays. 

A surcharge like a coupon will can either be a fixed value or a variable percentage. 

A surcharge can change over time the value used during appointment creation will stored with the appointment. 

A surcharge will have a name and a short description, A surcharged is applied to the pre tax package cost after discounts.







I am taking a simplified  