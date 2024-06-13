I won't say I have warned you ;-)

This full paper is certainly the more in-depth explanation about drawbacks of stackful Coroutines: https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1364r0.pdf. But those drawbacks should be mitigated by this other paper than comes in response: https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0866r0.pdf

The valid points are:
- Stackoverflow errors are confusing and hard to debug
- It is less efficient than stackless coroutines
- The higher memory usage of stackful coroutines can make thread usage more relevant
- Using it across threads is shooting you in the foot

In my humble opinion, those points are not enough to make stackful coroutines irrelevant, and I still trust in it. But depending on your usage, you might take those drawbacks under considerations.