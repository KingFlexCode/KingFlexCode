[← Back to my profile](../README.md)

# What happens if a payment update arrives twice?

A student buys five lessons online. The payment goes through, but the payment provider doesn’t get a reply from our website in time. It sends the same confirmation again. The student should still have five lessons.

This is one of the cases I think about while testing checkout for the Avian website rebuild. I use a test payment and fictional records.

## What I check

| Event | Expected result |
| --- | --- |
| The first payment confirmation arrives | One paid order for five lessons |
| The same confirmation arrives again | The order still covers five lessons |
| A full refund arrives before any lessons are used | The original order and refund are both traceable, with no lessons available from that order |
| An older payment confirmation arrives late | The order stays refunded |

The easy mistake is to check only the last message. A confirmation can be genuine and still be out of date. I want to know which payment it belongs to and what’s already happened to that payment.

## The check that keeps me honest

I also try a second, separate purchase of the same package. If I match only on the student and the dollar amount, I could accidentally ignore a real sale. The two purchases should each have their own payment reference.

That’s why I look at both the payment history and what the office can actually book. A receipt can look right while the lesson balance is wrong.
