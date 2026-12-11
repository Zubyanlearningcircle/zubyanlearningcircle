
# Zubyan Learning Circle

## Set up Razorpay payments

1. Create or sign in to your Razorpay account and complete its account verification.
2. In the Razorpay Dashboard, create a **Payment Link** with the charge you want to collect.
3. Copy the secure link (it should start with `https://rzp.io/`) into `razorpayPaymentLink` near the bottom of `index.html`.
4. Publish the site. To change the charge later, create a new Payment Link with the new amount and replace the link in `index.html`.

The site only needs the hosted Payment Link; never put your Razorpay API secret or password in this static website.
