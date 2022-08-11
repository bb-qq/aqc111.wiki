This page summarizes the reports from users to investigate whether your hardware supports this driver or not. And you can find which ethernet dongle is popular.

You may also be interested in [Popular Switches](https://github.com/bb-qq/r8152/wiki/Popular-Switches) page to upgrade your network.

# Contributions

* Reports are accepted in [this thread](https://github.com/bb-qq/aqc111/issues/79). 
* Of course, creating an individual issue to explain details is welcome. 
* Don't mind if there is already a report for the same environment. 
  * For other users, multiple reports are useful to determine stability and popularity.

***I would appreciate it if you join here!***

If you visited here from some external forums, please share URLs of them. I will gather reports from there and add them to this page.

# Meaning of Status

* **Not work**
  * Failed to install the driver or the device is not recognized correctly
* **Work**
  * The device seems to work correctly
  * It is expected to work stably, but further verification is needed.
* **Stable**
  * No major issue over 2 weeks
  * No major issue with large file transfer(at least 30min, speed degradation due to thermal throttling may occur)
* **Unstable**
  * Disconnection or other major issues are observed under long-term use or high load condition
* **Slow**
  * The device works, but it has performance issues

# Compatibility table

* Older models or models that come with less memory seem to have stability/performance issues with the USB Host controller or kernel driver.
  * However, since hardware seems to have individual differences, it is difficult to say whether drivers will work on your hardware or not.
* Recently released drivers apply stability enhancement settings by default. Some of the old reports of non-working/unstable may include cases that are not an issue now.
* If you find the same configuration as yours in this table and want further information, click the "Status" and ask the author of its report.
* [The compatibility table of the r8152 driver](https://github.com/bb-qq/r8152/wiki/Compatibility) is also helpful in determining platform stability trends.

| DS model               | product                                         | Status report             | Note |
|:-----------------------|:------------------------------------------------|:--------------------------|:------------------------|
| DS918+ (apollolake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | Stable                    | Author's environment    |
| DS918+ (apollolake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/1) | |
| DS918+ (apollolake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/1) | |
| DS918+ (apollolake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/58#issuecomment-1009657159) | Need to enable Low-Power mode |
| DS918+ (apollolake)    | [SABRENT NT-SS5G](https://amzn.to/3bi8QI0)      | [Work](https://github.com/bb-qq/aqc111/issues/77#issuecomment-1201144185) | Need to use 1.3.3.0-8 or above |
| DS718+ (apollolake)    | [Sonnet Solo5G USB-C to 5 GBASE-T Ethernet Adaptor](https://amzn.to/3JTbEZe) | [Unstable](https://github.com/bb-qq/aqc111/issues/37) |  |
| DS418play (apollolake) | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/58) | |
| DS418play (apollolake) | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/65#issuecomment-1201486189) | Need to use 1.3.3.0-7 or above |
| DS1019+ (apollolake)   | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/31) | |
| DS1019+ (apollolake)   | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/31) | |
| DS1019+ (apollolake)   | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/61) | suddenly writes slower, but seems to not driver issue |
| DS620slim (apollolake) | [StarTech.com US5GA30](https://amzn.to/3pcq90u) | [Work](https://github.com/bb-qq/aqc111/issues/47) | |
| DS620slim (apollolake) | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/64) | |
| DS620slim (apollolake) | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/76) | |
| DS920+ (geminilake)    | [StarTech.com US5GA30](https://amzn.to/3pcq90u) | [Work](https://github.com/bb-qq/aqc111/issues/30) | MUST use the front USB port |
| DS920+ (geminilake)    | [SABRENT NT-SS5G](https://amzn.to/3bi8QI0)      | [Work](https://github.com/bb-qq/aqc111/issues/30#issuecomment-917237008) | MUST use the front USB port. Losing the network connection every 2-3 days when back ports are used |
| DS920+ (geminilake)    | [SABRENT NT-SS5G](https://amzn.to/3bi8QI0)      | [Work](https://github.com/bb-qq/aqc111/issues/46) | |
| DS920+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/54) | |
| DS920+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/55) | |
| DS920+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/56) | Not good upstream (1.1Gbps) |
| DS920+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/65#issuecomment-1201486189) | Need to use 1.3.3.0-7 or above |
| DS920+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/77#issuecomment-1202714388) | Need to use 1.3.3.0-8 or above |
| DS720+ (geminilake)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/58#issuecomment-1101832792) | Need to enable Low-Power mode |
| DS1821+ (v1000)        | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e) ?    | [Work](https://github.com/bb-qq/aqc111/issues/34#issuecomment-822010097) | |
| DS916+ (braswell)      | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/4) | |
| DS916+ (braswell)      | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/12) | Need to use the front port |
| DS916+ (braswell)      | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/17) | |
| DS916+ (braswell)      | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/18) | |
| DS416play (braswell)   | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/pull/6) | |
| DS716+ II (braswell)   | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/7#issuecomment-678737631) | |
| DS216play (monaco)     | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/19) | |
| DS1819+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/2) | |
| DS1819+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/15) | |
| DS1819+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/23) | |
| DS1819+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/24) | |
| DS1819+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/25) | |
| DS1618+ (denverton)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/69#issuecomment-1117734971) | Need to use 1.3.3.0-7 or above |
| DS415+ (avaton)        | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/48) | |
| DS1815+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/7#issuecomment-583442777) | |
| DS1815+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/10) | |
| DS1815+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/11) | |
| DS1815+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/10#issuecomment-606507834) | |
| DS2415+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/7#issuecomment-599144691) | |
| DS2415+ (avaton)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/8) | |
| DS1812+ (cedarview)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/14) | |
| DS1813+ (cedarview)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/42) | |
| RS2214RP+ (cedarview)  | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/42#issuecomment-869869531) | |
| DS420j (rtd1296)       | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Work](https://github.com/bb-qq/aqc111/issues/51) | |
| DS418 (rtd1296)        | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/70) | |
| RS819 (rtd1296)        | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Unstable](https://github.com/bb-qq/aqc111/issues/71) | |
| RS3614XS (bromolow)    | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Slow](https://github.com/bb-qq/aqc111/issues/63) | |
| DS416slim (armada38x)  | [QNAP QNA-UC5G1T](https://amzn.to/2A2aI1e)      | [Not work](https://github.com/bb-qq/aqc111/issues/73) | |

| DS | []() | [Work]() | |