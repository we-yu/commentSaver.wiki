How to read from DB by ORM, SQLAlchemy.
```
    def is_already_scraped2(self, article_id):
        debug_print("Func: is_already_scraped2()")
        # article_idをキーにDBから記事情報を取得
        filter_condition = ArticleList.article_id == article_id
        result = self.db.select(ArticleList, filter_condition)
        
        matched_records = result.count()
        
        # 既にレコードが存在するかチェックする。

        fetched_record = None

        # 1件発見(正常)
        if matched_records == 1:
            # レコードが存在する場合
            if result[0].last_res_id is not None:
                # スクレイピング済みであれば
                fetched_record = result[0]
                debug_print("Already scraped. Last res no is ", fetched_record.last_res_id)
            else:
                # スクレイピングがまだであれば
                scraped = False
                last_res_no = 0 # last_res_idにNULLが設定されている場合
        elif matched_records >= 2:
            # レコードが2件以上存在する場合はエラー
            # 異常ケース
            ErrorHandler.handle_error(None, f"Duplicate records found. article_id = {article_id}", PROGRAM_EXIT)
        else:
            # レコードが存在しない場合 = 未走査なら正常
            debug_print("Never scraped. article_id = ", article_id)

        return fetched_record
```
