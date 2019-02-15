# SIP Telephony

## SIP Codecs

### Choosing codecs priority

**Note:** optimal codecs priority can be another for you and it depends be based on requirements to voice quality, link utilization, and support by hardware.  

Following list is constructed based on voice quality requirement with its decreasing while moving to the bottom of the list (codecs on the top providing best voice quality, but consumpts more network traffic):  
* G.722
* G.711 (A-law), (known as PCMA)
* G.711 (μ-law), (known as PCMU)
* OPUS
* G.726
* G.721
* iLBC
* G.729
* G.722.1
* G.722.2 (known as AMR-WB)
* GSM-FR (known as GSM)
* G.723

**Sources:** [wikipedia.org](https://en.wikipedia.org/wiki/Comparison_of_audio_coding_formats), [wiki.sipnet.ru](https://wiki.sipnet.ru/index.php?title=%D0%9A%D0%BE%D0%B4%D0%B5%D0%BA%D0%B8), [wiki.sipnet.ru](https://wiki.sipnet.ru/index.php/%D0%9A%D0%BE%D0%B4%D0%B5%D0%BA_OPUS), [grandstreamnetworks.ru](https://web.archive.org/web/20180706014454/grandstreamnetworks.ru/content/view/11/74)