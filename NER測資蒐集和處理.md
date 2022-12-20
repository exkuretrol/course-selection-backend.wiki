## 蒐集和處理的步驟如下:
1. 蒐集測資。這是我們用來蒐集測資用的系統 → <[點擊我](https://dev.kuaz.info/upload)>。

2. 對測資分割成一個一個的字並給予相對應的標籤。這是我們用來對測資進行分割和上標籤的網站 → <[點擊我](https://dev.kuaz.info)>。

&emsp;&emsp;下面是訓練測資的JSON檔內容範例:
```json
{"tokens":["星","期","三","下","午","雄","健","老","師","的","課"],"tags":["B-TIME","I-TIME","E-TIME","B-TIME","E-TIME","B-PEOPLE","E-PEOPLE","O","O","O","O"]}
{"tokens":["資","訊","學","院","的","微","積","分","一"],"tags":["B-DEPARTMENT","I-DEPARTMENT","I-DEPARTMENT","E-DEPARTMENT","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["李","御","璽","老","師","的","機","器","學","習"],"tags":["B-PEOPLE","I-PEOPLE","E-PEOPLE","O","O","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["資","工","系","陳","老","師","的","電","子","電","路"],"tags":["B-DEPARTMENT","I-DEPARTMENT","E-DEPARTMENT","S-PEOPLE","O","O","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["資","工","系","星","期","一","早","上","的","選","修","課"],"tags":["B-DEPARTMENT","I-DEPARTMENT","E-DEPARTMENT","B-TIME","I-TIME","E-TIME","B-TIME","E-TIME","O","B-CATEGORY","E-CATEGORY","O"]}
{"tokens":["我","要","找","游","利","星","期","五","的","課"],"tags":["O","O","O","B-PEOPLE","E-PEOPLE","B-TIME","I-TIME","E-TIME","O","O"]}
{"tokens":["資","工","系","的","資","料","結","構"],"tags":["B-CAMPUS","I-CAMPUS","E-CAMPUS","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["尋","找","顏","秀","珍","老","師","的","課","表"],"tags":["O","O","B-PEOPLE","I-PEOPLE","E-PEOPLE","O","O","O","B-CURRICULUM","E-CURRICULUM"]}
{"tokens":["星","期","二","下","午","的","0","7","0","8","0","9","選","修","課"],"tags":["B-TIME","I-TIME","E-TIME","B-TIME","E-TIME","O","B-TIME","E-TIME","B-TIME","E-TIME","B-TIME","E-TIME","B-CATEGORY","E-CATEGORY","O"]}
{"tokens":["尋","找","資","傳","系","大","二","的","必","修","課"],"tags":["O","O","B-DEPARTMENT","I-DEPARTMENT","E-DEPARTMENT","B-GRADE","E-GRADE","O","B-CATEGORY","E-CATEGORY","O"]}
{"tokens":["資","工","系","李","開","輝","老","師","的","計","算","機","結","構"],"tags":["B-SUBJECT","E-SUBJECT","O","B-PEOPLE","I-PEOPLE","E-PEOPLE","O","O","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["資","工","系","星","期","一","王","老","師","的","課"],"tags":["B-DEPARTMENT","E-DEPARTMENT","O","B-TIME","I-TIME","E-TIME","S-PEOPLE","O","O","O","O"]}
{"tokens":["統","資","系","陳","老","師","的","課","表"],"tags":["B-SUBJECT","E-SUBJECT","O","S-PEOPLE","O","O","O","B-CURRICULUM","E-CURRICULUM"]}
{"tokens":["我","想","找","李","遠","坤","的","微","積","分","二"],"tags":["O","O","O","B-PEOPLE","I-PEOPLE","E-PEOPLE","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
{"tokens":["尋","找","資","管","系","的","程","式","設","計","一"],"tags":["O","O","B-DEPARTMENT","E-DEPARTMENT","O","O","B-SUBJECT","I-SUBJECT","I-SUBJECT","I-SUBJECT","E-SUBJECT"]}
```
&emsp;&emsp;我們是用BIOES標注法，所以標籤前面會有B、I、E、S其中一個。 B:開頭 I:中間 E:結尾 O:不重要 S:單詞(EX:陳 -> S-PEOPLE)。  
&emsp;&emsp;如果今天要新增一個新標籤，只需在訓練的JSON檔增加一個文本和相對應的標籤即可，如下。
```json
{"tokens":["我","要","找","北","極","熊"],"tags":["O","O","O","B-ANIMAL","I-ANIMAL","E-ANIMAL"]}
```  
&emsp;&emsp;下圖為目前我們所用的所有標籤。

1. `CAMPUS`=校區
1. `CATEGORY`=選別(選修、必修）
1. `CLASS`=班級
1. `CREDIT`=學分
1. `DEPARTMENT`=系別
1. `EDUCATION`二學制（大學部、碩士班）
1. `GRADE`=年級
1. `GRADUATE`=畢業班
1. `INTERNSHIP`=實習課
1. `PEOPLE`=老師
1. `SEMESTER`=學期
1. `SUBJECT`=科目
1. `TIME`=時間
1. `O`=其他（不重要）