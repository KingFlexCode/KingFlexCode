[← Back to my profile](../README.md)

# How many lessons can I book?

A student who buys ten lessons and takes four still has six left. If two are already on the calendar, the person at the front desk can book four more. I wanted the student record to make both answers easy to explain.

## Following one package

Here’s a fictional example using ordinary driving lessons from a single active, paid package.

| What just happened | Used | Reserved | Available to book |
| --- | ---: | ---: | ---: |
| Student buys ten lessons | 0 | 0 | 10 |
| Completes four | 4 | 0 | 6 |
| Schedules two | 4 | 2 | 4 |
| Cancels one of those two | 4 | 1 | 5 |
| Misses the other, recorded as a no-show | 5 | 0 | 5 |

The last row is the one I’d check first in a code review. A no-show consumes a lesson that was already reserved. Subtracting it from the available balance again would charge the student twice.

## What I check when the numbers look wrong

1. **Start with the purchase.** A highway lesson and a standard lesson have different rules. I keep their balances separate.
2. **Follow the appointment history.** A reservation moves to used when the student completes the lesson or misses it. A cancellation releases the reservation.
3. **Check the source records.** If two historical imports might describe the same lesson, I want to review the evidence before counting it twice. Missing evidence should stay visible.

For this example, used + reserved + available should always equal ten. Expired packages and approved exceptions need their own checks. I want the person at the desk to be able to explain a number by pointing to the purchase and appointments behind it.
