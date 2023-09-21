This issue is inherited from [this discussion](https://github.com/lf-lang/lingua-franca/discussions/1626), mostly from @edwardalee's description. I'm writing this issue to try to make a more readable document as that discussion is very long. 

# Motivation
<img width="592" alt="image" src="https://user-images.githubusercontent.com/8513334/223158587-664148b6-eeb6-4ce4-a5d3-41df5961f24e.png">
Suppose that the Sender, which triggers at 100ms intervals, only occasionally sends an output message, say, on average, every few seconds. Currently, Sender sends LTC, ABS, and NET messages every 100 msec, even with no interesting information. In the below visualization (from @ChadliaJerad), the RTI is on the left, the Sender in the middle, and the Receiver on the right. Every message is redundant because Receiver has nothing to do with those messages (its next event tag is 2 sec, which is the timeout value). So if we can eliminate those messages, network overhead can be reduced.

![diagram](https://github.com/lf-lang/reactor-c/assets/78055940/29e65070-9282-453e-a6d7-e8c6a7bd3c83)

# Solution
A new message type, **Next Downstream Tag (NDT)** is proposed to resolve this inefficiency. When the RTI receives a `NET` from a downstream federate, it should notify upstream federates with an `NDT` message. Federates should maintain a `ndt_queue` (sorted by tag) that keeps track of `NDT` messages received from the RTI. Whenever an upstream federate reaches completion of a tag `g`, it has to check the NDT queue and _if there is no output being produced_, send an `LTC(g)` (and NET) **iff* `g >= peek(ndt_queue)`.

## NET Handling Mechanism
### RTI Side
When the RTI receives a `NET(g_d)`, it sends `NDT(g_d)` to upstream federates that have not yet completed `g_d`. As a further performance optimization, the RTI may decide to only send `NDT` to federates that produce a lot of `LTC` and `NET` messages without producing output.

### Federate Side
When an upstream federate receives an `NDT(g_d)`, it should
1. Push the tag `t_d` onto the `ndt_queue`.
3. If output is being produced or `g_d <= g`, send `LTC(g_d)` and proper `NET` so that the RTI can give a grant to downstream federates.
4. Pop the `ndt_queue` until `peek(ndt_queue) > g`

A federate doesn’t have to send `ABS`, `NET`, or `LTC` at the tag `g` if `g < peek(ndt_queue)`. Of course, `NET` and `LTC` should be sent if there is any actual output.

## Things to discuss
- How do we efficiently look up which federates to send an `NDT` to?
- How can we handle a federation with cyclic dependency between federates? Do we just break the cycle at the point of the sender of the `NET` in response to which an `NDT` should be send?