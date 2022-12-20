##  使用步驟如下:

請先前到[ckip-transformers](https://github.com/ckiplab/ckip-transformers)的github網站，將整份檔案下載下來。  
環境及套件請參照我們的教學網址-[python-環境](https://github.com/exkuretrol/11002-course-selection/wiki/使用方法#python-環境)。  
  
1. 先開啟 `ckip-transformers/example/` 的 `example.py` 。並將原本的 `ner_driver = CkipNerChunker(model="bert-base")` 的括號內容改成 `(model_name="你的模型路徑")` ，範例如下。  
```Python
ner_driver = CkipNerChunker(model_name="/tmp/example")
```  
2. 再將下面`text`中改成你想測試的句子，如下。  
```
text = ["星期一的選修課", "李御璽老師星期三的課", "桃園校區資工系星期一下午一年級的必修課"]
```  
&emsp;&emsp;若想要在執行中不斷的輸入測資去辨識，可以參照我們的程式 [11002-course-selection/python/example/ner.py](https://github.com/exkuretrol/11002-course-selection/blob/main/python/example/ner.py)  

3. 在其目錄下執行 `example.py` ，範例指令如下:  
```
python example.py
```  
&emsp;&emsp;執行結果如下:  
![image](https://user-images.githubusercontent.com/74603417/208688393-55730114-8d03-4a30-9196-5b9fecfb062b.png)
