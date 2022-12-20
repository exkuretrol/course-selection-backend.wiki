## 訓練步驟如下:
請先去[huggingface/transformers](https://github.com/huggingface/transformers)的github網站，將整份檔案下載下來。  
環境及套件請參照我們的教學網址-[python-環境](https://github.com/exkuretrol/11002-course-selection/wiki/使用方法#python-環境)。
  
1. 下載完後，請到huggingface-transformer中的 `transformers/examples/pytorch/token-classification` 文件夾裡並開啟 `run_ner.py` 修改裡面的程式。請在 `AutoModelForTokenClassification.from_pretrained()` (大約346行)裡，增加 `ignore_mismatched_sizes=True`，如下。
```Python
model = AutoModelForTokenClassification.from_pretrained(
        model_args.model_name_or_path,
        from_tf=bool(".ckpt" in model_args.model_name_or_path),
        config=config,
        cache_dir=model_args.cache_dir,
        revision=model_args.model_revision,
        use_auth_token=True if model_args.use_auth_token else None,
        ignore_mismatched_sizes=True,   #重要
    )
```
&emsp;&emsp;因為我們訓練的文本中的類別數量和模型中的類別數量不同，因此要將其一致就須加入這行便可解決問題。[參考網站](https://stackoverflow.com/questions/69194640/mismatched-size-on-bertforsequenceclassification-from-transformers-and-multiclas)

2. 在其目錄下執行 `run_ner.py` ，範例指令如下:  
```
python run_ner.py \
--model_name_or_path ckiplab/bert-base-chinese-ner \
--tokenizer_name ckiplab/bert-base-chinese \
--train_file train.json \
--validation_file val.json \
--text_column_name tokens \
--label_column_name tags \
--output_dir /tmp/example \
--do_train \
--do_eval
```
&emsp;&emsp;每行的意義如下:  
&emsp;&emsp;&emsp;--放入預訓練模型(我們放的是CKIP的BERT模型)  
&emsp;&emsp;&emsp;--放入標記器模型(我們放的是CKIP的BERT模型)  
&emsp;&emsp;&emsp;--放入訓練集檔案  
&emsp;&emsp;&emsp;--放入驗證集檔案  
&emsp;&emsp;&emsp;--放入訓練的欄位名稱  
&emsp;&emsp;&emsp;--放入預測的欄位名稱  
&emsp;&emsp;&emsp;--放入存放的檔案路徑(資料夾會自動根據你給的路徑創建並把模型存入)  
&emsp;&emsp;&emsp;--開始訓練  
&emsp;&emsp;&emsp;--開始驗證  

&emsp;&emsp;訓練完的結果如下圖:  
  
![image](https://user-images.githubusercontent.com/74603417/208682059-72424fd5-028c-43c0-9c3d-3582a9ac8a35.png)
