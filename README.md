# مكتبة jupysql للغة APL

مكتبة sql للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `sql`.

## التثبيت

```
عمار مكتبة تحميل jupysql
```

أو من داخل مشروعك:

```apl
استورد sql
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `sql`، فلازم تكون متسطبة:

```
pip install jupysql
```

## الكلمات اللي بتضيفها

**218 عنصراً عربياً** (الدوال: 201، الثوابت: 17).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سقل_بارس_بارس` | `sql.parse.parse` | دالة |
| `سقل_بارس_جد_ناميد_باراميتيرس` | `sql.parse.find_named_parameters` | دالة |
| `سقل_بارس_قسّم_ارجس_اند_سقل` | `sql.parse.split_args_and_sql` | دالة |
| `سقل_بارس_كونيكتيون_نص_فروم_دسن_سيكتيون` | `sql.parse.connection_str_from_dsn_section` | دالة |
| `سقل_بارس_كونيكتيونس_ملف` | `sql.parse.ConnectionsFile` | دالة |
| `سقل_بارس_كونيكتيونس_ملف_جلب_افتراضي_كونيكتيون_ورل` | `sql.parse.ConnectionsFile.get_default_connection_url` | دالة |
| `سقل_بارس_ماجيك_ارجس` | `sql.parse.magic_args` | دالة |
| `سقل_بارس_ويثاوت_سقل_كومينت` | `sql.parse.without_sql_comment` | دالة |
| `سقل_بارس_يسكاب_نص_سليسينج_نوتاتيون` | `sql.parse.escape_string_slicing_notation` | دالة |
| `سقل_بارس_يسكاب_نص_ليتيرالس_ويث_كولون_بريفيكس` | `sql.parse.escape_string_literals_with_colon_prefix` | دالة |
| `سقل_بلوت_بار` | `sql.plot.bar` | دالة |
| `سقل_بلوت_بوكسبلوت` | `sql.plot.boxplot` | دالة |
| `سقل_بلوت_بي` | `sql.plot.pie` | دالة |
| `سقل_بلوت_هيستوجرام` | `sql.plot.histogram` | دالة |
| `سقل_تريتس_باراميتيرس` | `sql.traits.Parameters` | دالة |
| `سقل_تريتس_باراميتيرس_فاليدات` | `sql.traits.Parameters.validate` | دالة |
| `سقل_جبلوت_جيوم_جيوم_جيوم` | `sql.ggplot.geom.geom.geom` | دالة |
| `سقل_جبلوت_جيوم_جيوم_جيوم_دراو` | `sql.ggplot.geom.geom.geom.draw` | دالة |
| `سقل_خطأ_هاندلير_هاندل_استثناء` | `sql.error_handler.handle_exception` | دالة |
| `سقل_ديسبلي_تابل` | `sql.display.Table` | دالة |
| `سقل_ديسبلي_تابل_2` | `sql.display.table` | دالة |
| `سقل_ديسبلي_كونيكتيونس_تابل` | `sql.display.ConnectionsTable` | دالة |
| `سقل_ديسبلي_لينك` | `sql.display.Link` | دالة |
| `سقل_ديسبلي_ميساج` | `sql.display.Message` | دالة |
| `سقل_ديسبلي_ميساج_2` | `sql.display.message` | دالة |
| `سقل_ديسبلي_ميساج_سوكسيس` | `sql.display.message_success` | دالة |
| `سقل_ديسبلي_ميساج_هتمل` | `sql.display.message_html` | دالة |
| `سقل_ديسبلي_ميساج_وارنينج` | `sql.display.message_warning` | دالة |
| `سقل_ستور_SQL_ستور` | `sql.store.SQLStore` | دالة |
| `سقل_ستور_SQL_ستور_ريندير` | `sql.store.SQLStore.render` | دالة |
| `سقل_ستور_SQL_ستور_ستور` | `sql.store.SQLStore.store` | دالة |
| `سقل_ستور_SQL_ستور_ينفير_ديبيندينسيس` | `sql.store.SQLStore.infer_dependencies` | دالة |
| `سقل_ستور_SQL_كويري` | `sql.store.SQLQuery` | دالة |
| `سقل_ستور_SQL_كويري_احذف_سنيبيت_ديبيندينسي` | `sql.store.SQLQuery.remove_snippet_dependency` | دالة |
| `سقل_ستور_جلب_ديبيندينتس_فور_مفتاح` | `sql.store.get_dependents_for_key` | دالة |
| `سقل_ستور_جلب_كل_مفاتيح` | `sql.store.get_all_keys` | دالة |
| `سقل_ستور_جلب_مفتاح_ديبيندينتس` | `sql.store.get_key_dependents` | دالة |
| `سقل_ستور_ديل_سافيد_مفتاح` | `sql.store.del_saved_key` | دالة |
| `سقل_ستور_هل_سافيد_سنيبيت` | `sql.store.is_saved_snippet` | دالة |
| `سقل_شغّل_بجسبيسيال_فاك_نتيجة_بروكسي` | `sql.run.pgspecial.FakeResultProxy` | دالة |
| `سقل_شغّل_بجسبيسيال_فاك_نتيجة_بروكسي_أغلق` | `sql.run.pgspecial.FakeResultProxy.close` | دالة |
| `سقل_شغّل_بجسبيسيال_فاك_نتيجة_بروكسي_فروم_قائمة` | `sql.run.pgspecial.FakeResultProxy.from_list` | دالة |
| `سقل_شغّل_بجسبيسيال_هاندل_بوستجريس_سبيسيال` | `sql.run.pgspecial.handle_postgres_special` | دالة |
| `سقل_شغّل_تابل_كوستوم_بريتي_تابل` | `sql.run.table.CustomPrettyTable` | دالة |
| `سقل_شغّل_تابل_كوستوم_بريتي_تابل_أضف_روس` | `sql.run.table.CustomPrettyTable.add_rows` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط` | `sql.run.resultset.ResultSet` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_أغلق` | `sql.run.resultset.ResultSet.close` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_بار` | `sql.run.resultset.ResultSet.bar` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_بلوت` | `sql.run.resultset.ResultSet.plot` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_بولارس_بيانات_فرام` | `sql.run.resultset.ResultSet.PolarsDataFrame` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_بي` | `sql.run.resultset.ResultSet.pie` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_بيانات_فرام` | `sql.run.resultset.ResultSet.DataFrame` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_ديكتس` | `sql.run.resultset.ResultSet.dicts` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_فيتش_فور_ريبر_يف_نيديد` | `sql.run.resultset.ResultSet.fetch_for_repr_if_needed` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_فيتشال` | `sql.run.resultset.ResultSet.fetchall` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_فيتشماني` | `sql.run.resultset.ResultSet.fetchmany` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_قاموس` | `sql.run.resultset.ResultSet.dict` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_كسف` | `sql.run.resultset.ResultSet.csv` | دالة |
| `سقل_شغّل_ريسولتسيت_نتيجة_ضبط_مارك_فيتشينج_اس_دون` | `sql.run.resultset.ResultSet.mark_fetching_as_done` | دالة |
| `سقل_شغّل_ريسولتسيت_وندوبليكات_فيلد_ناميس` | `sql.run.resultset.unduplicate_field_names` | دالة |
| `سقل_شغّل_سباركداتافرام_سبارك_كورسور` | `sql.run.sparkdataframe.SparkCursor` | دالة |
| `سقل_شغّل_سباركداتافرام_سبارك_نتيجة_بروكسي` | `sql.run.sparkdataframe.SparkResultProxy` | دالة |
| `سقل_شغّل_سباركداتافرام_سبارك_نتيجة_بروكسي_أغلق` | `sql.run.sparkdataframe.SparkResultProxy.close` | دالة |
| `سقل_شغّل_سباركداتافرام_سبارك_نتيجة_بروكسي_فيتشماني` | `sql.run.sparkdataframe.SparkResultProxy.fetchmany` | دالة |
| `سقل_شغّل_سباركداتافرام_سبارك_نتيجة_بروكسي_فيتشون` | `sql.run.sparkdataframe.SparkResultProxy.fetchone` | دالة |
| `سقل_شغّل_سباركداتافرام_هاندل_سبارك_داتافرام` | `sql.run.sparkdataframe.handle_spark_dataframe` | دالة |
| `سقل_شغّل_شغّل_سيليكت_دف_نوع` | `sql.run.run.select_df_type` | دالة |
| `سقل_شغّل_شغّل_شغّل_ستاتيمينتس` | `sql.run.run.run_statements` | دالة |
| `سقل_شغّل_شغّل_هل_بوستجريس_ور_ريدشيفت` | `sql.run.run.is_postgres_or_redshift` | دالة |
| `سقل_شغّل_شغّل_هل_سبارك` | `sql.run.run.is_spark` | دالة |
| `سقل_شغّل_كسف_CSV_نتيجة_ديسكريبتور` | `sql.run.csv.CSVResultDescriptor` | دالة |
| `سقل_شغّل_كسف_CSV_وريتير` | `sql.run.csv.CSVWriter` | دالة |
| `سقل_شغّل_كسف_CSV_وريتير_وريتيرو` | `sql.run.csv.CSVWriter.writerow` | دالة |
| `سقل_شغّل_كسف_CSV_وريتير_وريتيروس` | `sql.run.csv.CSVWriter.writerows` | دالة |
| `سقل_كمد_بروفيل_بروفيل` | `sql.cmd.profile.profile` | دالة |
| `سقل_كمد_تابليس_تابليس` | `sql.cmd.tables.tables` | دالة |
| `سقل_كمد_سنيبيتس_سنيبيتس` | `sql.cmd.snippets.snippets` | دالة |
| `سقل_كمد_كمد_وتيلس_كمد_بارسير` | `sql.cmd.cmd_utils.CmdParser` | دالة |
| `سقل_كمد_كمد_وتيلس_كمد_بارسير_خطأ` | `sql.cmd.cmd_utils.CmdParser.error` | دالة |
| `سقل_كمد_كمد_وتيلس_كمد_بارسير_يكسيت` | `sql.cmd.cmd_utils.CmdParser.exit` | دالة |
| `سقل_كمد_كولومنس_كولومنس` | `sql.cmd.columns.columns` | دالة |
| `سقل_كمد_كونيكت_كونيكت` | `sql.cmd.connect.connect` | دالة |
| `سقل_كمد_يكسبلور_يكسبلور` | `sql.cmd.explore.explore` | دالة |
| `سقل_كولومن_جويسير_كولومن` | `sql.column_guesser.Column` | دالة |
| `سقل_كولومن_جويسير_كولومن_جويسير_ميكسين` | `sql.column_guesser.ColumnGuesserMixin` | دالة |
| `سقل_كولومن_جويسير_كولومن_جويسير_ميكسين_جويس_بلوت_كولومنس` | `sql.column_guesser.ColumnGuesserMixin.guess_plot_columns` | دالة |
| `سقل_كولومن_جويسير_كولومن_جويسير_ميكسين_جويس_بي_كولومنس` | `sql.column_guesser.ColumnGuesserMixin.guess_pie_columns` | دالة |
| `سقل_كولومن_جويسير_هل_كوانتيتي` | `sql.column_guesser.is_quantity` | دالة |
| `سقل_كوماند_SQL_بلوت_كوماند` | `sql.command.SQLPlotCommand` | دالة |
| `سقل_كوماند_SQL_كوماند` | `sql.command.SQLCommand` | دالة |
| `سقل_كوماند_SQL_كوماند_ضبط_سقل_ويث` | `sql.command.SQLCommand.set_sql_with` | دالة |
| `سقل_كونيكتيون_خطأ_هاندلينج_ينستال_كوماند` | `sql.connection.error_handling.install_command` | دالة |
| `سقل_كونيكتيون_كونيكتيون_DBAPI_كونيكتيون` | `sql.connection.connection.DBAPIConnection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_DBAPI_كونيكتيون_إلى_تابل` | `sql.connection.connection.DBAPIConnection.to_table` | دالة |
| `سقل_كونيكتيون_كونيكتيون_DBAPI_كونيكتيون_راو_يكسيكوت` | `sql.connection.connection.DBAPIConnection.raw_execute` | دالة |
| `سقل_كونيكتيون_كونيكتيون_SQL_التشيمي_كونيكتيون` | `sql.connection.connection.SQLAlchemyConnection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_SQL_التشيمي_كونيكتيون_أغلق` | `sql.connection.connection.SQLAlchemyConnection.close` | دالة |
| `سقل_كونيكتيون_كونيكتيون_SQL_التشيمي_كونيكتيون_إلى_تابل` | `sql.connection.connection.SQLAlchemyConnection.to_table` | دالة |
| `سقل_كونيكتيون_كونيكتيون_SQL_التشيمي_كونيكتيون_راو_يكسيكوت` | `sql.connection.connection.SQLAlchemyConnection.raw_execute` | دالة |
| `سقل_كونيكتيون_كونيكتيون_افتراضي_الياس_فور_ينجين` | `sql.connection.connection.default_alias_for_engine` | دالة |
| `سقل_كونيكتيون_كونيكتيون_جلب_ميسينج_باكاج_سوجيستيون_نص` | `sql.connection.connection.get_missing_package_suggestion_str` | دالة |
| `سقل_كونيكتيون_كونيكتيون_ديتيكت_دوكدب_سوماريز_ور_سيليكت` | `sql.connection.connection.detect_duckdb_summarize_or_select` | دالة |
| `سقل_كونيكتيون_كونيكتيون_راوغ_قاموس_جلب` | `sql.connection.connection.rough_dict_get` | دالة |
| `سقل_كونيكتيون_كونيكتيون_سبارك_كونيكت_كونيكتيون` | `sql.connection.connection.SparkConnectConnection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_سبارك_كونيكت_كونيكتيون_أغلق` | `sql.connection.connection.SparkConnectConnection.close` | دالة |
| `سقل_كونيكتيون_كونيكتيون_سبارك_كونيكت_كونيكتيون_إلى_تابل` | `sql.connection.connection.SparkConnectConnection.to_table` | دالة |
| `سقل_كونيكتيون_كونيكتيون_سبارك_كونيكت_كونيكتيون_راو_يكسيكوت` | `sql.connection.connection.SparkConnectConnection.raw_execute` | دالة |
| `سقل_كونيكتيون_كونيكتيون_ضبط_سقلالتشيمي_يسولاتيون_ليفيل` | `sql.connection.connection.set_sqlalchemy_isolation_level` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير` | `sql.connection.connection.ConnectionManager` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_أغلق_كل` | `sql.connection.connection.ConnectionManager.close_all` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_أغلق_كونيكتيون_ويث_ديسكريبتور` | `sql.connection.connection.ConnectionManager.close_connection_with_descriptor` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_حمّل_افتراضي_كونيكتيون_فروم_ملف_يف_أي` | `sql.connection.connection.ConnectionManager.load_default_connection_from_file_if_any` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_ديسبلي_كورينت_كونيكتيون` | `sql.connection.connection.ConnectionManager.display_current_connection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_ضبط` | `sql.connection.connection.ConnectionManager.set` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_فروم_كونيكت_نص` | `sql.connection.connection.ConnectionManager.from_connect_str` | دالة |
| `سقل_كونيكتيون_كونيكتيون_كونيكتيون_ماناجير_كونيكتيونس_تابل` | `sql.connection.connection.ConnectionManager.connections_table` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون` | `sql.connection.connection.AbstractConnection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_أغلق` | `sql.connection.connection.AbstractConnection.close` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_إلى_تابل` | `sql.connection.connection.AbstractConnection.to_table` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_جلب_كور_يدينتيفيرس` | `sql.connection.connection.AbstractConnection.get_curr_identifiers` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_راو_يكسيكوت` | `sql.connection.connection.AbstractConnection.raw_execute` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_هل_وس_باكتيك_تيمبلات` | `sql.connection.connection.AbstractConnection.is_use_backtick_template` | دالة |
| `سقل_كونيكتيون_كونيكتيون_مجرد_كونيكتيون_يكسيكوت` | `sql.connection.connection.AbstractConnection.execute` | دالة |
| `سقل_كونيكتيون_كونيكتيون_نتيجة_ضبط_كوليكتيون` | `sql.connection.connection.ResultSetCollection` | دالة |
| `سقل_كونيكتيون_كونيكتيون_نتيجة_ضبط_كوليكتيون_أغلق_كل` | `sql.connection.connection.ResultSetCollection.close_all` | دالة |
| `سقل_كونيكتيون_كونيكتيون_نتيجة_ضبط_كوليكتيون_ألحق` | `sql.connection.connection.ResultSetCollection.append` | دالة |
| `سقل_كونيكتيون_كونيكتيون_نتيجة_ضبط_كوليكتيون_هل_آخر` | `sql.connection.connection.ResultSetCollection.is_last` | دالة |
| `سقل_كونيكتيون_كونيكتيون_هل_بيب_249_كومبليانت` | `sql.connection.connection.is_pep249_compliant` | دالة |
| `سقل_كونيكتيون_كونيكتيون_هل_سبارك` | `sql.connection.connection.is_spark` | دالة |
| `سقل_كونيكتيون_كونيكتيون_يكستراكت_مودول_اسم_فروم_مودول_نوت_فاوند_خطأ` | `sql.connection.connection.extract_module_name_from_ModuleNotFoundError` | دالة |
| `سقل_كونيكتيون_كونيكتيون_يكستراكت_مودول_اسم_فروم_نو_سوتش_مودول_خطأ` | `sql.connection.connection.extract_module_name_from_NoSuchModuleError` | دالة |
| `سقل_ماجيك_بلوت_سقل_بلوت_ماجيك` | `sql.magic_plot.SqlPlotMagic` | دالة |
| `سقل_ماجيك_بلوت_سقل_بلوت_ماجيك_يكسيكوت` | `sql.magic_plot.SqlPlotMagic.execute` | دالة |
| `سقل_ماجيك_جلب_كويري_نوع` | `sql.magic.get_query_type` | دالة |
| `سقل_ماجيك_حمّل_سقل_ماجيك_كونفيجس` | `sql.magic.load_SqlMagic_configs` | دالة |
| `سقل_ماجيك_حمّل_يبيثون_يكستينسيون` | `sql.magic.load_ipython_extension` | دالة |
| `سقل_ماجيك_ريندير_ماجيك` | `sql.magic.RenderMagic` | دالة |
| `سقل_ماجيك_ريندير_ماجيك_سقلريندير` | `sql.magic.RenderMagic.sqlrender` | دالة |
| `سقل_ماجيك_سقل_ماجيك` | `sql.magic.SqlMagic` | دالة |
| `سقل_ماجيك_سقل_ماجيك_تشيك_عشوائي_ارجومينتس` | `sql.magic.SqlMagic.check_random_arguments` | دالة |
| `سقل_ماجيك_سقل_ماجيك_يكسيكوت` | `sql.magic.SqlMagic.execute` | دالة |
| `سقل_ماجيك_ضبط_كونفيجس` | `sql.magic.set_configs` | دالة |
| `سقل_ماجيك_كمد_سقل_كمد_ماجيك` | `sql.magic_cmd.SqlCmdMagic` | دالة |
| `سقل_ماجيك_كمد_سقل_كمد_ماجيك_يكسيكوت` | `sql.magic_cmd.SqlCmdMagic.execute` | دالة |
| `سقل_ماجيك_كمد_كمد_بارسير` | `sql.magic_cmd.CmdParser` | دالة |
| `سقل_ماجيك_كمد_كمد_بارسير_خطأ` | `sql.magic_cmd.CmdParser.error` | دالة |
| `سقل_ماجيك_كمد_كمد_بارسير_يكسيت` | `sql.magic_cmd.CmdParser.exit` | دالة |
| `سقل_وارنينجس_جوبي_SQL_رولباك_بيرفورميد` | `sql.warnings.JupySQLRollbackPerformed` | دالة |
| `سقل_وارنينجس_جوبي_SQL_كوتيد_ناميد_باراميتيرس_وارنينج` | `sql.warnings.JupySQLQuotedNamedParametersWarning` | دالة |
| `سقل_وتيل_إلى_وبير_يف_سنوفلاك_كون` | `sql.util.to_upper_if_snowflake_conn` | دالة |
| `سقل_وتيل_بارس_تومل_خطأ` | `sql.util.parse_toml_error` | دالة |
| `سقل_وتيل_بارس_سقل_ريسولتس_إلى_جسون` | `sql.util.parse_sql_results_to_json` | دالة |
| `سقل_وتيل_بريتي_برينت` | `sql.util.pretty_print` | دالة |
| `سقل_وتيل_تشيك_دوبليكات_ارجومينتس` | `sql.util.check_duplicate_arguments` | دالة |
| `سقل_وتيل_جد_أغلق_طابق` | `sql.util.find_close_match` | دالة |
| `سقل_وتيل_جد_أغلق_طابق_إعداد` | `sql.util.find_close_match_config` | دالة |
| `سقل_وتيل_جد_مسار_فروم_روت` | `sql.util.find_path_from_root` | دالة |
| `سقل_وتيل_جلب_افتراضي_كونفيجس` | `sql.util.get_default_configs` | دالة |
| `سقل_وتيل_جلب_سطر_كونتينت_فروم_تومل` | `sql.util.get_line_content_from_toml` | دالة |
| `سقل_وتيل_جلب_سوجيستيونس_ميساج` | `sql.util.get_suggestions_message` | دالة |
| `سقل_وتيل_جلب_وسير_كونفيجس` | `sql.util.get_user_configs` | دالة |
| `سقل_وتيل_حمّل_تومل` | `sql.util.load_toml` | دالة |
| `سقل_وتيل_ريندير_نص_وسينج_ناميسباك` | `sql.util.render_string_using_namespace` | دالة |
| `سقل_وتيل_سانيتيز_يدينتيفير` | `sql.util.sanitize_identifier` | دالة |
| `سقل_وتيل_ستريب_مولتيبل_تشارس` | `sql.util.strip_multiple_chars` | دالة |
| `سقل_وتيل_سطّح` | `sql.util.flatten` | دالة |
| `سقل_وتيل_شو_ديبريكاتيون_وارنينج` | `sql.util.show_deprecation_warning` | دالة |
| `سقل_وتيل_فاليدات_موتوالي_يكسكلوسيف_ارجس` | `sql.util.validate_mutually_exclusive_args` | دالة |
| `سقل_وتيل_فاليدات_نونيدينتيفير_كونيكتيون` | `sql.util.validate_nonidentifier_connection` | دالة |
| `سقل_وتيل_كاس_ينسينسيتيف_طابق` | `sql.util.case_insensitive_match` | دالة |
| `سقل_وتيل_كونفيرت_إلى_علمي` | `sql.util.convert_to_scientific` | دالة |
| `سقل_وتيل_هل_رينديرينج_ريكويريد` | `sql.util.is_rendering_required` | دالة |
| `سقل_وتيل_هل_سقلالتشيمي_خطأ` | `sql.util.is_sqlalchemy_error` | دالة |
| `سقل_وتيل_هل_فاليد_بيثون_كود` | `sql.util.is_valid_python_code` | دالة |
| `سقل_وتيل_هل_نون_سقلالتشيمي_خطأ` | `sql.util.is_non_sqlalchemy_error` | دالة |
| `سقل_وتيل_يف_سوبسترينج_يكسيستس` | `sql.util.if_substring_exists` | دالة |
| `سقل_وتيل_يكسباند_ارجس` | `sql.util.expand_args` | دالة |
| `سقل_وتيل_يكستراكت_تابليس_فروم_كويري` | `sql.util.extract_tables_from_query` | دالة |
| `سقل_وتيل_ينكلوس_تابل_ويث_داوبل_كوتاتيونس` | `sql.util.enclose_table_with_double_quotations` | دالة |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_تابل_ويدجيت` | `sql.widgets.table_widget.table_widget.TableWidget` | دالة |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_تابل_ويدجيت_أضف_إلى_هتمل` | `sql.widgets.table_widget.table_widget.TableWidget.add_to_html` | دالة |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_تابل_ويدجيت_إنشاء_تابل` | `sql.widgets.table_widget.table_widget.TableWidget.create_table` | دالة |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_تابل_ويدجيت_حمّل_تيستس` | `sql.widgets.table_widget.table_widget.TableWidget.load_tests` | دالة |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_تابل_ويدجيت_ريجيستير_كوم` | `sql.widgets.table_widget.table_widget.TableWidget.register_comm` | دالة |
| `سقل_ويدجيتس_وتيلس_حمّل_جس` | `sql.widgets.utils.load_js` | دالة |
| `سقل_ويدجيتس_وتيلس_حمّل_كس` | `sql.widgets.utils.load_css` | دالة |
| `سقل_ويدجيتس_وتيلس_حمّل_ملف` | `sql.widgets.utils.load_file` | دالة |
| `سقل_ويدجيتس_وتيلس_ضبط_تيمبلات_بارامس` | `sql.widgets.utils.set_template_params` | دالة |
| `سقل_ويدجيتس_وتيلس_يكستراكت_فونكتيون_حسب_اسم` | `sql.widgets.utils.extract_function_by_name` | دالة |
| `سقل_يكسيبتيونس_استثناء_فاكتوري` | `sql.exceptions.exception_factory` | دالة |
| `سقل_ينسبيكت_تابل_ديسكريبتيون` | `sql.inspect.TableDescription` | دالة |
| `سقل_ينسبيكت_تابليس` | `sql.inspect.Tables` | دالة |
| `سقل_ينسبيكت_جلب_تابل_إحصاءات` | `sql.inspect.get_table_statistics` | دالة |
| `سقل_ينسبيكت_جلب_تابل_ناميس` | `sql.inspect.get_table_names` | دالة |
| `سقل_ينسبيكت_جلب_ستشيما_ناميس` | `sql.inspect.get_schema_names` | دالة |
| `سقل_ينسبيكت_جلب_كولومنس` | `sql.inspect.get_columns` | دالة |
| `سقل_ينسبيكت_داتاباس_ينسبيكتيون` | `sql.inspect.DatabaseInspection` | دالة |
| `سقل_ينسبيكت_سوبورت_فقط_سقل_التشيمي_كونيكتيون` | `sql.inspect.support_only_sql_alchemy_connection` | دالة |
| `سقل_ينسبيكت_فيتش_سقل_ويث_باجيناتيون` | `sql.inspect.fetch_sql_with_pagination` | دالة |
| `سقل_ينسبيكت_كولومنس` | `sql.inspect.Columns` | دالة |
| `سقل_ينسبيكت_هل_تابل_يكسيستس` | `sql.inspect.is_table_exists` | دالة |
| `سقل_تريتس_VALUE_وارنينج` | `sql.traits.VALUE_WARNING` | ثابت |
| `سقل_خطأ_هاندلير_CTE_MSG` | `sql.error_handler.CTE_MSG` | ثابت |
| `سقل_خطأ_هاندلير_بوستجريس_MSG` | `sql.error_handler.POSTGRES_MSG` | ثابت |
| `سقل_خطأ_هاندلير_وريجينال_ERROR` | `sql.error_handler.ORIGINAL_ERROR` | ثابت |
| `سقل_ديسبلي_تابل_TITLE` | `sql.display.Table.TITLE` | ثابت |
| `سقل_ديسبلي_كونيكتيونس_تابل_TITLE` | `sql.display.ConnectionsTable.TITLE` | ثابت |
| `سقل_كونيكتيون_بلومبير_DOCS_LINK_STR` | `sql.connection.PLOOMBER_DOCS_LINK_STR` | ثابت |
| `سقل_كونيكتيون_كونيكتيون_BASE_DOC_URL` | `sql.connection.connection.BASE_DOC_URL` | ثابت |
| `سقل_كونيكتيون_كونيكتيون_BASE_دريفيرس_URL` | `sql.connection.connection.BASE_DRIVERS_URL` | ثابت |
| `سقل_كونيكتيون_كونيكتيون_IS_سقلالتشيمي_ONE` | `sql.connection.connection.IS_SQLALCHEMY_ONE` | ثابت |
| `سقل_كونيكتيون_كونيكتيون_بلومبير_DOCS_LINK_STR` | `sql.connection.connection.PLOOMBER_DOCS_LINK_STR` | ثابت |
| `سقل_ماجيك_IF_NOT_سيليكت_ميساج` | `sql.magic.IF_NOT_SELECT_MESSAGE` | ثابت |
| `سقل_ماجيك_IF_سيليكت_ميساج` | `sql.magic.IF_SELECT_MESSAGE` | ثابت |
| `سقل_وتيل_داوبل_QUOTE` | `sql.util.DOUBLE_QUOTE` | ثابت |
| `سقل_وتيل_سينجل_QUOTE` | `sql.util.SINGLE_QUOTE` | ثابت |
| `سقل_وتيل_كونفيجوراتيون_DOCS_STR` | `sql.util.CONFIGURATION_DOCS_STR` | ثابت |
| `سقل_ويدجيتس_تابل_ويدجيت_تابل_ويدجيت_BASE_DIR` | `sql.widgets.table_widget.table_widget.BASE_DIR` | ثابت |
