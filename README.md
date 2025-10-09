# Assignment-5.1

2. For this assignment I just treated each value as a string and heavily relied on the values_count() method.

3. I couldn't find any missing data that would impact analysis.

4. I found that the random acceptance rate to be 56.8%, I used this as the minimum value for determining wether or not a population was worth marketing towards.

5. This was a keystone visualization, since most people rejected the bar coupon yet we were able to dramatically improve acceptance rates based on a few demographic features.  The same is true for the Coffee House coupon, acceptance is almost equally split but focusing on specific attributes we can increase that number dramatically.  Please refer to the notebook for the visualization as this is the first time i have really used Git and don't know if i can insert pictures into a readme file.

6. The temperature is seems to be a dramatic factor in the overall acceptance of a coupon.  If i had more time I'd like to include this in further analysis.

   Bar Coupon Analysis

   1.  Refer to the notebook
   2.  The acceptance ratio is 41.00%
   3.  The total number of accepted coupons is 413 and the total number is 2017
       The acceptance ratio for the 3 or fewer group is 20.475954387704512%
       The total number of accepted coupons is 153 and the total number is 2017
       The acceptance ratio for the 4 or more group is 7.585523054040655%
   4.  The total number of accepted coupons is 616 and the total number is 2017
       The acceptance ratio for the 4 or more group is 30.540406544372832%
       There is a significant difference in accepting the coupon if you are of age and go more than once a month
   5.  The total number of accepted coupons is 1805 and the total number is 2017
       The acceptance ratio for the 4 or more group is 89.4893406048587%
   6.  The total number of accepted coupons is 1790 and the total number is 2017
       The acceptance ratio for Group 1 is 88.74566187407041%
       The total number of accepted coupons is 812 and the total number is 2017
       The acceptance ratio for Group 2 is 40.257808626673274%
       The total number of accepted coupons is 344 and the total number is 2017
       The acceptance ratio for Group 3 is 17.055032226078335%
   7.  My hypothesis is that people who accept bar coupons is that they are typically making more money than $50,000, not Widowed, don't have kids in the car and are over the age of 30


Independent Investigation:

I looked at the people accepting the coffee house coupon and the inverse of some of the bar coupon criteria.  

The first group filtering criteria is:
  (Bar == "never" | Bar == "less1") & passanger != "Kid(s)" & maritalStatus != "Widowed"
The second group filtering criteria is:
  (Bar == "never" | Bar == "less1") & (age != "21" | age != "26")
The third group filtering criteria is:
  (RestaurantLessThan20 == "4~8" | RestaurantLessThan20 == "gt8") & (income == "Less than $12500" | income == "$12500 - $24999" | income == "$25000 - $37499" | income == "$37500 - $49999")

The total number of accepted coupons is 2511 and the total number is 3996
The acceptance ratio for coffee_group 1 is 62.83783783783784%
The total number of accepted coupons is 2714 and the total number is 3996
The acceptance ratio for coffee_group 2 is 67.91791791791792%
The total number of accepted coupons is 733 and the total number is 3996
The acceptance ratio for coffee_group 3 is 18.343343343343342%

As a follow on investigation I'd add the weather as well as a heat map of the relationship of the different columns correlate to the acceptance of the coupon.
