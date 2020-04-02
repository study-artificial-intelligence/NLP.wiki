## [langdetect](https://pypi.org/project/langdetect/)<br>
  * Install: ```pip install langdetect```
  * Languages: supports 55 languages [(ISO 639-1 codes)](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
    ```
    af, ar, bg, bn, ca, cs, cy, da, de, el, en, es, et, fa, fi, fr, gu, he,
    hi, hr, hu, id, it, ja, kn, ko, lt, lv, mk, ml, mr, ne, nl, no, pa, pl,
    pt, ro, ru, sk, sl, so, sq, sv, sw, ta, te, th, tl, tr, uk, ur, vi, zh-cn, zh-tw
    ```
  * Basic Usage
    1) Detect the language of the text:
       ```python
       >>> from langdetect import detect
       >>> detect("War doesn't show who's right, just who's left")
       'en'
       >>> detect("어제, 오늘, 내일")
       'ko'
       ```
 
    2) Find out the probabilities for the top language:
       ```python
       >>> from langdetect import detect_langs
       >>> detect_langs("Otec matka syn.")
       [sk:0.572770823327, pl:0.292872522702, cs:0.134356653968]
       ```
  * Note<br>
    **The language detection algorithm is non-deterministic**:<br>If you try to run it on a text which is either too short or too ambiguous, you might get different results every time you run it.<br>
    To enforce consistent result, call the following code before the first language detection:
    ```python
    from langdetect import DetectorFactory
    DetectorFactory.seed = 0
    ```


<br><br><br>

## [pypapago](https://github.com/Beomi/pypapago)
* Unofficial
* Install: ```pip install -U pypapago```
* Languages
  ```
  ko, en, ja, zh-CN, zh-TW, es, fr, vi, th, id
  ```
* Basic Usage
  1) Default: ___ Language to Korean
     ```python
     from pypapago import Translator

     translator = Translator()

     result = translator.translate('I am GROOT')
     print(result) # 나는 그루트다
     ```
  2) Source / Target Language
     ```python
     from pypapago import Translator

     translator = Translator()

     result = translator.translate(
         '카카오는 파파고를 좋아해',
         source='ko',
         target='en',
     )
     print(result) # Kakao likes papago.
     ```