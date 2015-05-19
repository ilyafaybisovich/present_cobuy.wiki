Stripe allows us to collect payment details without processing them, giving us tokens for that payment that can be processed at a later date.

Therefore we can collect payment details when a person contributes, but only process these at the point that the final contribution has been made.

In terms of the first MVP we will allow a user to make one payment towards a gift they can change this amount and we will destroy the token and replace it, but they cannot make multiples.

https://stripe.com/docs/tutorials/charges

##Email Receipts##

Stripe provides the facility to email receipts to users on purchase.

https://stripe.com/blog/email-receipts
https://stripe.com/blog/improved-email-receipts