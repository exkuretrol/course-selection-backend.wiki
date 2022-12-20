請先去[huggingface/transformers](https://github.com/huggingface/transformers)的github網站，將整份檔案下載下來。  
下載完後，請到huggingface-transformer中的`transformers/examples/pytorch/token-classification`文件夾裡並開啟`run_ner.py`修改裡面的程式。  
請在`AutoModelForTokenClassification.from_pretrained()`(大約346行)裡，增加`ignore_mismatched_sizes=True`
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
因為我們訓練的文本中的類別數量和模型中的類別數量不同，因此要將其一致就須加入這行便可解決問題。  
[參考網站](https://stackoverflow.com/questions/69194640/mismatched-size-on-bertforsequenceclassification-from-transformers-and-multiclas)