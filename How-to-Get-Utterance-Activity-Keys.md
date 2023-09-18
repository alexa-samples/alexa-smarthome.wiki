Sometimes, when debugging issues with your skill, Amazon may ask you to provide utterance activity keys to help pinpoint the exact utterances that failed.

_**Note**: For customers of other regions such as UK, Germany or any other marketplace, replace amazon.com with amazon.co.uk, amazon.de, or your respective Amazon marketplace domain as needed. Other steps remain the same._

To get an utterance activity key:

1. Go to the "Review Voice History" section of your Amazon account: https://www.amazon.com/alexa-privacy/apd/rvh
2. Open your browser's web developer console by using the following steps:
   * **Firefox:**
      1. To the right of the address bar, click the hamburger menu icon (three horizontal lines)
      2. Click **More Tools**
      3. Click **Web Developer Tools**
      4. Click the **Console** tab
   * **Chrome:**
      1. To the right of the address bar, click the hamburger menu icon (three horizontal lines)
      2. Click **More Tools**
      3. Click **Developer Tools**
      4. Click the **Console** tab
3. On the [Review Voice History](https://www.amazon.com/alexa-privacy/apd/rvh) page, click to expand an interaction
4. 4. Observe that the activity key for that interaction will be printed in the "Console" tab. It will look similar to the following: A1412N2U20AXFQ#1694546396232#A1Z88NGR2BK6A2#G0B16D0493720033
<img width="1004" alt="activity_key_in_console" src="https://github.com/alexa-samples/alexa-smarthome/assets/20098785/4ba38f83-f0b4-4e6a-ae12-5ccfb0402ca5">

