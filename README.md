# مكتبة pulsar_galaxy_lib للغة APL

مكتبة pulsar للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pulsar`.

## التثبيت

```
عمار مكتبة تحميل pulsar_galaxy_lib
```

أو من داخل مشروعك:

```apl
استورد pulsar
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pulsar`، فلازم تكون متسطبة:

```
pip install pulsar-galaxy-lib
```

## الكلمات اللي بتضيفها

**258 عنصراً عربياً** (الدوال: 154، الثوابت: 104).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بولسار_ذاكرة_مؤقتة_بيرسيستينك_بيرسيستينك_ستور` | `pulsar.cache.persistence.PersistenceStore` | دالة |
| `بولسار_ذاكرة_مؤقتة_بيرسيستينك_بيرسيستينك_ستور_أغلق` | `pulsar.cache.persistence.PersistenceStore.close` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة` | `pulsar.cache.Cache` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ديستيناتيون` | `pulsar.cache.Cache.destination` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ريكويريد` | `pulsar.cache.Cache.cache_required` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ملف` | `pulsar.cache.Cache.cache_file` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ملف_افيلابل` | `pulsar.cache.Cache.file_available` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ملف_مابير` | `pulsar.cache.CacheFileMapper` | دالة |
| `بولسار_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ملف_مابير_جلب` | `pulsar.cache.CacheFileMapper.get` | دالة |
| `بولسار_ذاكرة_مؤقتة_وتيل_اتوميسيش_موف` | `pulsar.cache.util.atomicish_move` | دالة |
| `بولسار_ذاكرة_مؤقتة_وتيل_وقت` | `pulsar.cache.util.Time` | دالة |
| `بولسار_ذاكرة_مؤقتة_وتيل_وقت_نو` | `pulsar.cache.util.Time.now` | دالة |
| `بولسار_سكريبتس_إعداد_بلاتفورم_ارجومينت_بارسير` | `pulsar.scripts.config.PlatformArgumentParser` | دالة |
| `بولسار_سكريبتس_إعداد_بلاتفورم_ارجومينت_بارسير_أضف_ارجومينت` | `pulsar.scripts.config.PlatformArgumentParser.add_argument` | دالة |
| `بولسار_سكريبتس_إعداد_مين` | `pulsar.scripts.config.main` | دالة |
| `بولسار_سكريبتس_سيرف_إيقاف_دايمون` | `pulsar.scripts.serve.stop_daemon` | دالة |
| `بولسار_سكريبتس_سيرف_مين` | `pulsar.scripts.serve.main` | دالة |
| `بولسار_كلينت_إعداد_وتيل_اقرأ_ملف` | `pulsar.client.config_util.read_file` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج` | `pulsar.client.amqp_exchange.PulsarExchange` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_استهلك` | `pulsar.client.amqp_exchange.PulsarExchange.consume` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_اك_ماناجير` | `pulsar.client.amqp_exchange.PulsarExchange.ack_manager` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_بوبليش` | `pulsar.client.amqp_exchange.PulsarExchange.publish` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_ريبوبليش_وناكنوليدجيد` | `pulsar.client.amqp_exchange.PulsarExchange.republish_unacknowledged` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_كونيكتيون` | `pulsar.client.amqp_exchange.PulsarExchange.connection` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_بولسار_يكستشانج_هيرتبيت` | `pulsar.client.amqp_exchange.PulsarExchange.heartbeat` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_بارس_اك_كودس` | `pulsar.client.amqp_exchange_factory.parse_ack_kwds` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_بارس_امقب_بوبليش_كودس` | `pulsar.client.amqp_exchange_factory.parse_amqp_publish_kwds` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_بارس_امقب_كونيكت_سل_بارامس` | `pulsar.client.amqp_exchange_factory.parse_amqp_connect_ssl_params` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_بارس_امقب_هيرتبيت` | `pulsar.client.amqp_exchange_factory.parse_amqp_heartbeat` | دالة |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_جلب_يكستشانج` | `pulsar.client.amqp_exchange_factory.get_exchange` | دالة |
| `بولسار_كلينت_ترانسبورت_ترانسينت_هتب_ستاتوس_كود` | `pulsar.client.transport.transient.http_status_code` | دالة |
| `بولسار_كلينت_ترانسبورت_ترانسينت_هل_ترانسبورت_خطأ` | `pulsar.client.transport.transient.is_transport_error` | دالة |
| `بولسار_كلينت_ترانسبورت_ترانسينت_هل_ترانسينت_هتب_خطأ` | `pulsar.client.transport.transient.is_transient_http_error` | دالة |
| `بولسار_كلينت_ترانسبورت_توس_توس_وبلود_خطأ` | `pulsar.client.transport.tus.TusUploadError` | دالة |
| `بولسار_كلينت_ترانسبورت_توس_توس_وبلود_ملف` | `pulsar.client.transport.tus.tus_upload_file` | دالة |
| `بولسار_كلينت_ترانسبورت_توس_جد_توس_يندبوينت` | `pulsar.client.transport.tus.find_tus_endpoint` | دالة |
| `بولسار_كلينت_ترانسبورت_جلب_ترانسبورت` | `pulsar.client.transport.get_transport` | دالة |
| `بولسار_كلينت_ترانسبورت_ريكويستس_بوست_بايتات` | `pulsar.client.transport.requests.post_bytes` | دالة |
| `بولسار_كلينت_ترانسبورت_ريكويستس_بوست_ملف` | `pulsar.client.transport.requests.post_file` | دالة |
| `بولسار_كلينت_ترانسبورت_ريكويستس_جلب_ملف` | `pulsar.client.transport.requests.get_file` | دالة |
| `بولسار_كلينت_ترانسبورت_ستاندارد_ورليب_ترانسبورت` | `pulsar.client.transport.standard.UrllibTransport` | دالة |
| `بولسار_كلينت_ترانسبورت_ستاندارد_ورليب_ترانسبورت_يكسيكوت` | `pulsar.client.transport.standard.UrllibTransport.execute` | دالة |
| `بولسار_كلينت_ترانسبورت_سش_رسينك_بوست_ملف` | `pulsar.client.transport.ssh.rsync_post_file` | دالة |
| `بولسار_كلينت_ترانسبورت_سش_رسينك_جلب_ملف` | `pulsar.client.transport.ssh.rsync_get_file` | دالة |
| `بولسار_كلينت_ترانسبورت_سش_سكب_بوست_ملف` | `pulsar.client.transport.ssh.scp_post_file` | دالة |
| `بولسار_كلينت_ترانسبورت_سش_سكب_جلب_ملف` | `pulsar.client.transport.ssh.scp_get_file` | دالة |
| `بولسار_كلينت_ترانسبورت_كورل_بوست_ملف` | `pulsar.client.transport.curl.post_file` | دالة |
| `بولسار_كلينت_ترانسبورت_كورل_بيكورل_ترانسبورت` | `pulsar.client.transport.curl.PycurlTransport` | دالة |
| `بولسار_كلينت_ترانسبورت_كورل_بيكورل_ترانسبورت_يكسيكوت` | `pulsar.client.transport.curl.PycurlTransport.execute` | دالة |
| `بولسار_كلينت_ترانسبورت_كورل_جلب_حجم` | `pulsar.client.transport.curl.get_size` | دالة |
| `بولسار_كلينت_ترانسبورت_كورل_جلب_ملف` | `pulsar.client.transport.curl.get_file` | دالة |
| `بولسار_كلينت_جالاكسي_بيوك_جالاكسي_BYOC_ريجيستراتيون_خطأ` | `pulsar.client.galaxy_byoc.GalaxyBYOCRegistrationError` | دالة |
| `بولسار_كلينت_جالاكسي_بيوك_ريجيستير_ويث_جالاكسي` | `pulsar.client.galaxy_byoc.register_with_galaxy` | دالة |
| `بولسار_كلينت_ديستيناتيون_سوبميت_بارامس` | `pulsar.client.destination.submit_params` | دالة |
| `بولسار_كلينت_ديستيناتيون_ورل_إلى_ديستيناتيون_بارامس` | `pulsar.client.destination.url_to_destination_params` | دالة |
| `بولسار_كلينت_ديكوراتورس_إعادة_محاولة` | `pulsar.client.decorators.retry` | دالة |
| `بولسار_كلينت_ديكوراتورس_بارس_جسون` | `pulsar.client.decorators.parseJson` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_بويلد` | `pulsar.client.setup_handler.build` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_بويلد_جوب_إعداد` | `pulsar.client.setup_handler.build_job_config` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_ريموت_سيتوب_هاندلير` | `pulsar.client.setup_handler.RemoteSetupHandler` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_ريموت_سيتوب_هاندلير_سيتوب` | `pulsar.client.setup_handler.RemoteSetupHandler.setup` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_لوكال_سيتوب_هاندلير` | `pulsar.client.setup_handler.LocalSetupHandler` | دالة |
| `بولسار_كلينت_سيتوب_هاندلير_لوكال_سيتوب_هاندلير_سيتوب` | `pulsar.client.setup_handler.LocalSetupHandler.setup` | دالة |
| `بولسار_كلينت_كونتينير_جوب_إعداد_كويكسيكوتيون_كونتينير_كوماند` | `pulsar.client.container_job_config.CoexecutionContainerCommand` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت` | `pulsar.client.object_client.ObjectStoreClient` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_إنشاء` | `pulsar.client.object_client.ObjectStoreClient.create` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_احذف` | `pulsar.client.object_client.ObjectStoreClient.delete` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_جلب_بيانات` | `pulsar.client.object_client.ObjectStoreClient.get_data` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_جلب_ستور_وساج_بيرسينت` | `pulsar.client.object_client.ObjectStoreClient.get_store_usage_percent` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_جلب_فيلينام` | `pulsar.client.object_client.ObjectStoreClient.get_filename` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_حجم` | `pulsar.client.object_client.ObjectStoreClient.size` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_حدّث_فروم_ملف` | `pulsar.client.object_client.ObjectStoreClient.update_from_file` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_ملف_ريدي` | `pulsar.client.object_client.ObjectStoreClient.file_ready` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_يكسيستس` | `pulsar.client.object_client.ObjectStoreClient.exists` | دالة |
| `بولسار_كلينت_وبجيكت_كلينت_وبجيكت_ستور_كلينت_يمبتي` | `pulsar.client.object_client.ObjectStoreClient.empty` | دالة |
| `بولسار_كلينت_وتيل_أضف_يكسيكوتابل_بيتس` | `pulsar.client.util.add_executable_bits` | دالة |
| `بولسار_كلينت_وتيل_إعادة_محاولة_ميسينج_ساورك` | `pulsar.client.util.retry_missing_source` | دالة |
| `بولسار_كلينت_وتيل_إلى_أساس_64_جسون` | `pulsar.client.util.to_base64_json` | دالة |
| `بولسار_كلينت_وتيل_انسخ` | `pulsar.client.util.copy` | دالة |
| `بولسار_كلينت_وتيل_انسخ_إلى_مسار` | `pulsar.client.util.copy_to_path` | دالة |
| `بولسار_كلينت_وتيل_ترانسفير_يفينت_ماناجير` | `pulsar.client.util.TransferEventManager` | دالة |
| `بولسار_كلينت_وتيل_ترانسفير_يفينت_ماناجير_اكوير_يفينت` | `pulsar.client.util.TransferEventManager.acquire_event` | دالة |
| `بولسار_كلينت_وتيل_جسون_دومبس` | `pulsar.client.util.json_dumps` | دالة |
| `بولسار_كلينت_وتيل_جسون_لودس` | `pulsar.client.util.json_loads` | دالة |
| `بولسار_كلينت_وتيل_ديريكتوري_فيليس` | `pulsar.client.util.directory_files` | دالة |
| `بولسار_كلينت_وتيل_صفّي_ديستيناتيون_بارامس` | `pulsar.client.util.filter_destination_params` | دالة |
| `بولسار_كلينت_وتيل_فروم_أساس_64_جسون` | `pulsar.client.util.from_base64_json` | دالة |
| `بولسار_كلينت_وتيل_فريد_مسار_بريفيكس` | `pulsar.client.util.unique_path_prefix` | دالة |
| `بولسار_كلينت_وتيل_كلينت_جسون_ينكودير` | `pulsar.client.util.ClientJsonEncoder` | دالة |
| `بولسار_كلينت_وتيل_كلينت_جسون_ينكودير_افتراضي` | `pulsar.client.util.ClientJsonEncoder.default` | دالة |
| `بولسار_كلينت_وتيل_مسار_هيلبير` | `pulsar.client.util.PathHelper` | دالة |
| `بولسار_كلينت_وتيل_مسار_هيلبير_ريموت_اربط` | `pulsar.client.util.PathHelper.remote_join` | دالة |
| `بولسار_كلينت_وتيل_مسار_هيلبير_ريموت_اسم` | `pulsar.client.util.PathHelper.remote_name` | دالة |
| `بولسار_كلينت_وتيل_مسار_هيلبير_فروم_بوسيكس_ويث_جديد_أساس` | `pulsar.client.util.PathHelper.from_posix_with_new_base` | دالة |
| `بولسار_كلينت_وتيل_مسار_هيلبير_لوكال_اسم` | `pulsar.client.util.PathHelper.local_name` | دالة |
| `بولسار_كلينت_وتيل_مونيتور_ستيل` | `pulsar.client.util.MonitorStyle` | دالة |
| `بولسار_كلينت_وتيل_ميساج_كويوي_UUID_ستور` | `pulsar.client.util.MessageQueueUUIDStore` | دالة |
| `بولسار_كلينت_وتيل_ميساج_كويوي_UUID_ستور_جلب_وقت` | `pulsar.client.util.MessageQueueUUIDStore.get_time` | دالة |
| `بولسار_كلينت_وتيل_ميساج_كويوي_UUID_ستور_ضبط_وقت` | `pulsar.client.util.MessageQueueUUIDStore.set_time` | دالة |
| `بولسار_كلينت_وتيل_ميساج_كويوي_UUID_ستور_مفاتيح` | `pulsar.client.util.MessageQueueUUIDStore.keys` | دالة |
| `بولسار_كلينت_وتيل_هاردلينك` | `pulsar.client.util.hardlink` | دالة |
| `بولسار_كلينت_وتيل_هل_يكسيكوتابل` | `pulsar.client.util.is_executable` | دالة |
| `بولسار_كلينت_وتيل_يفينت_هولدير` | `pulsar.client.util.EventHolder` | دالة |
| `بولسار_كلينت_وتيل_يفينت_هولدير_ريليس` | `pulsar.client.util.EventHolder.release` | دالة |
| `بولسار_كلينت_وتيل_يفينت_هولدير_فيل` | `pulsar.client.util.EventHolder.fail` | دالة |
| `بولسار_كلينت_وتيل_يكستيرنال_يد` | `pulsar.client.util.ExternalId` | دالة |
| `بولسار_كلينت_وتيل_ينسور_ديريكتوري` | `pulsar.client.util.ensure_directory` | دالة |
| `بولسار_كلينت_يكسيبتيونس_اوتبوت_نوت_فاوند_استثناء` | `pulsar.client.exceptions.OutputNotFoundException` | دالة |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ` | `pulsar.client.exceptions.PulsarClientTransportError` | دالة |
| `بولسار_لوكس_قفل_ماناجير` | `pulsar.locks.LockManager` | دالة |
| `بولسار_لوكس_قفل_ماناجير_جلب_قفل` | `pulsar.locks.LockManager.get_lock` | دالة |
| `بولسار_لوكس_قفل_ماناجير_فري_قفل` | `pulsar.locks.LockManager.free_lock` | دالة |
| `بولسار_مين_اب_لوب` | `pulsar.main.app_loop` | دالة |
| `بولسار_مين_ابسولوت_إعداد_مسار` | `pulsar.main.absolute_config_path` | دالة |
| `بولسار_مين_ابلي_ينف_وفيريديس_اند_ديفاولتس` | `pulsar.main.apply_env_overrides_and_defaults` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير` | `pulsar.main.PulsarConfigBuilder` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير_إلى_قاموس` | `pulsar.main.PulsarConfigBuilder.to_dict` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير_بوبولات_خيارات` | `pulsar.main.PulsarConfigBuilder.populate_options` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير_حمّل` | `pulsar.main.PulsarConfigBuilder.load` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير_سيتوب_قاموس_تسجيل` | `pulsar.main.PulsarConfigBuilder.setup_dict_logging` | دالة |
| `بولسار_مين_بولسار_إعداد_بويلدير_سيتوب_ملف_تسجيل` | `pulsar.main.PulsarConfigBuilder.setup_file_logging` | دالة |
| `بولسار_مين_بولسار_ماناجير_إعداد_بويلدير` | `pulsar.main.PulsarManagerConfigBuilder` | دالة |
| `بولسار_مين_بولسار_ماناجير_إعداد_بويلدير_إلى_قاموس` | `pulsar.main.PulsarManagerConfigBuilder.to_dict` | دالة |
| `بولسار_مين_بولسار_ماناجير_إعداد_بويلدير_بوبولات_خيارات` | `pulsar.main.PulsarManagerConfigBuilder.populate_options` | دالة |
| `بولسار_مين_جد_يني` | `pulsar.main.find_ini` | دالة |
| `بولسار_مين_حمّل_اب_كونفيجوراتيون` | `pulsar.main.load_app_configuration` | دالة |
| `بولسار_مين_حمّل_بولسار_اب` | `pulsar.main.load_pulsar_app` | دالة |
| `بولسار_مين_مين` | `pulsar.main.main` | دالة |
| `بولسار_وتيل_انسخ_إلى_تيمب` | `pulsar.util.copy_to_temp` | دالة |
| `بولسار_وتيل_انسخ_إلى_مسار` | `pulsar.util.copy_to_path` | دالة |
| `بولسار_وتيل_ينوم` | `pulsar.util.enum` | دالة |
| `بولسار_وسير_اوث_ماناجير_جلب_وبجيكت` | `pulsar.user_auth.manager.get_object` | دالة |
| `بولسار_وسير_اوث_ماناجير_وسير_اوث_ماناجير` | `pulsar.user_auth.manager.UserAuthManager` | دالة |
| `بولسار_وسير_اوث_ماناجير_وسير_اوث_ماناجير_اوثوريز` | `pulsar.user_auth.manager.UserAuthManager.authorize` | دالة |
| `بولسار_وسير_اوث_ميثودس_الو_كل_دائماً_الو_اوث_ميثود` | `pulsar.user_auth.methods.allow_all.AlwaysAllowAuthMethod` | دالة |
| `بولسار_وسير_اوث_ميثودس_الو_كل_دائماً_الو_اوث_ميثود_اوثوريز` | `pulsar.user_auth.methods.allow_all.AlwaysAllowAuthMethod.authorize` | دالة |
| `بولسار_وسير_اوث_ميثودس_الو_كل_دائماً_الو_اوث_ميثود_اوثينتيكات` | `pulsar.user_auth.methods.allow_all.AlwaysAllowAuthMethod.authenticate` | دالة |
| `بولسار_وسير_اوث_ميثودس_وسيرليست_وسير_قائمة_اوث` | `pulsar.user_auth.methods.userlist.UserListAuth` | دالة |
| `بولسار_وسير_اوث_ميثودس_وسيرليست_وسير_قائمة_اوث_اوثوريز` | `pulsar.user_auth.methods.userlist.UserListAuth.authorize` | دالة |
| `بولسار_وسير_اوث_ميثودس_وسيرليست_وسير_قائمة_اوث_اوثينتيكات` | `pulsar.user_auth.methods.userlist.UserListAuth.authenticate` | دالة |
| `بولسار_وسير_اوث_ميثودس_ويدك_OIDC_اوث` | `pulsar.user_auth.methods.oidc.OIDCAuth` | دالة |
| `بولسار_وسير_اوث_ميثودس_ويدك_OIDC_اوث_اوثوريز` | `pulsar.user_auth.methods.oidc.OIDCAuth.authorize` | دالة |
| `بولسار_وسير_اوث_ميثودس_ويدك_OIDC_اوث_اوثينتيكات` | `pulsar.user_auth.methods.oidc.OIDCAuth.authenticate` | دالة |
| `بولسار_وسير_اوث_ميثودس_ويدك_جلب_توكين` | `pulsar.user_auth.methods.oidc.get_token` | دالة |
| `بولسار_وسير_اوث_ميثودس_ينتيرفاك_اوث_ميثود` | `pulsar.user_auth.methods.interface.AuthMethod` | دالة |
| `بولسار_وسير_اوث_ميثودس_ينتيرفاك_اوث_ميثود_اوثوريز` | `pulsar.user_auth.methods.interface.AuthMethod.authorize` | دالة |
| `بولسار_وسير_اوث_ميثودس_ينتيرفاك_اوث_ميثود_اوثينتيكات` | `pulsar.user_auth.methods.interface.AuthMethod.authenticate` | دالة |
| `بولسار_ويب_فراميورك_بويلد_فونك_ارجس` | `pulsar.web.framework.build_func_args` | دالة |
| `بولسار_ويب_فراميورك_راوتينج_اب` | `pulsar.web.framework.RoutingApp` | دالة |
| `بولسار_ويب_فراميورك_راوتينج_اب_أضف_راوت` | `pulsar.web.framework.RoutingApp.add_route` | دالة |
| `بولسار_ويب_فراميورك_كونترولير` | `pulsar.web.framework.Controller` | دالة |
| `بولسار_ويب_فراميورك_كونترولير_بودي` | `pulsar.web.framework.Controller.body` | دالة |
| `بولسار_ويب_فراميورك_ملف_ريسبونس` | `pulsar.web.framework.file_response` | دالة |
| `بولسار_ويب_فراميورك_ملف_مكرر` | `pulsar.web.framework.FileIterator` | دالة |
| `بولسار_RAW_كونتينت_URL` | `pulsar.RAW_CONTENT_URL` | ثابت |
| `بولسار_بروجيكت_EMAIL` | `pulsar.PROJECT_EMAIL` | ثابت |
| `بولسار_بروجيكت_NAME` | `pulsar.PROJECT_NAME` | ثابت |
| `بولسار_بروجيكت_OWNER` | `pulsar.PROJECT_OWNER` | ثابت |
| `بولسار_بروجيكت_URL` | `pulsar.PROJECT_URL` | ثابت |
| `بولسار_بروجيكت_اوثور` | `pulsar.PROJECT_AUTHOR` | ثابت |
| `بولسار_بروجيكت_وسيرام` | `pulsar.PROJECT_USERAME` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_AUTO_CONDA` | `pulsar.scripts.config.HELP_AUTO_CONDA` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_FORCE` | `pulsar.scripts.config.HELP_FORCE` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_HOST` | `pulsar.scripts.config.HELP_HOST` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_LOGIN` | `pulsar.scripts.config.HELP_LOGIN` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_LOGIN_ONLY` | `pulsar.scripts.config.HELP_LOGIN_ONLY` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_MQ` | `pulsar.scripts.config.HELP_MQ` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_NO_تسجيل` | `pulsar.scripts.config.HELP_NO_LOGGING` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_PIP_ينستال_ARGS_HELP` | `pulsar.scripts.config.HELP_PIP_INSTALL_ARGS_HELP` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_PORT` | `pulsar.scripts.config.HELP_PORT` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_RELAY_URL` | `pulsar.scripts.config.HELP_RELAY_URL` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_TOKEN` | `pulsar.scripts.config.HELP_TOKEN` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_WSGI_سيرفير` | `pulsar.scripts.config.HELP_WSGI_SERVER` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_ديريكتوري` | `pulsar.scripts.config.HELP_DIRECTORY` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_سوبيرفيسور` | `pulsar.scripts.config.HELP_SUPERVISOR` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_ليبدرما` | `pulsar.scripts.config.HELP_LIBDRMAA` | ثابت |
| `بولسار_سكريبتس_إعداد_HELP_ينستال` | `pulsar.scripts.config.HELP_INSTALL` | ثابت |
| `بولسار_سكريبتس_إعداد_IS_نوافذ` | `pulsar.scripts.config.IS_WINDOWS` | ثابت |
| `بولسار_سكريبتس_إعداد_RELAY_كريدينتيالس_فيلينام` | `pulsar.scripts.config.RELAY_CREDENTIALS_FILENAME` | ثابت |
| `بولسار_سكريبتس_إعداد_افتراضي_APP_YAML` | `pulsar.scripts.config.DEFAULT_APP_YAML` | ثابت |
| `بولسار_سكريبتس_إعداد_افتراضي_HOST` | `pulsar.scripts.config.DEFAULT_HOST` | ثابت |
| `بولسار_سكريبتس_إعداد_افتراضي_INI` | `pulsar.scripts.config.DEFAULT_INI` | ثابت |
| `بولسار_سكريبتس_إعداد_تسجيل_إعداد_سيكتيونس` | `pulsar.scripts.config.LOGGING_CONFIG_SECTIONS` | ثابت |
| `بولسار_سكريبتس_إعداد_ديسكريبتيون` | `pulsar.scripts.config.DESCRIPTION` | ثابت |
| `بولسار_سكريبتس_إعداد_كونفيجور_URL` | `pulsar.scripts.config.CONFIGURE_URL` | ثابت |
| `بولسار_كلينت_إعداد_وتيل_إعداد_TYPE_INI` | `pulsar.client.config_util.CONFIG_TYPE_INI` | ثابت |
| `بولسار_كلينت_إعداد_وتيل_إعداد_TYPE_JSON` | `pulsar.client.config_util.CONFIG_TYPE_JSON` | ثابت |
| `بولسار_كلينت_إعداد_وتيل_إعداد_TYPE_YAML` | `pulsar.client.config_util.CONFIG_TYPE_YAML` | ثابت |
| `بولسار_كلينت_إعداد_وتيل_افتراضي_إعداد_TYPE` | `pulsar.client.config_util.DEFAULT_CONFIG_TYPE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_FORCE_NOACK_KEY` | `pulsar.client.amqp_exchange.ACK_FORCE_NOACK_KEY` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_QUEUE_KEY` | `pulsar.client.amqp_exchange.ACK_QUEUE_KEY` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_QUEUE_سوفيكس` | `pulsar.client.amqp_exchange.ACK_QUEUE_SUFFIX` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_UUID_KEY` | `pulsar.client.amqp_exchange.ACK_UUID_KEY` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_UUID_ريسبونس_KEY` | `pulsar.client.amqp_exchange.ACK_UUID_RESPONSE_KEY` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_ACK_سوبميت_QUEUE_KEY` | `pulsar.client.amqp_exchange.ACK_SUBMIT_QUEUE_KEY` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_AMQP_افيلابل` | `pulsar.client.amqp_exchange.AMQP_AVAILABLE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_AMQP_ونافيلابل` | `pulsar.client.amqp_exchange.AMQP_UNAVAILABLE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_KOMBU_افيلابل` | `pulsar.client.amqp_exchange.KOMBU_AVAILABLE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_KOMBU_ونافيلابل` | `pulsar.client.amqp_exchange.KOMBU_UNAVAILABLE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_ACK_ماناجير_SLEEP` | `pulsar.client.amqp_exchange.DEFAULT_ACK_MANAGER_SLEEP` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_ريبوبليش_TIME` | `pulsar.client.amqp_exchange.DEFAULT_REPUBLISH_TIME` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_ريكونيكت_كونسومير_WAIT` | `pulsar.client.amqp_exchange.DEFAULT_RECONNECT_CONSUMER_WAIT` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_مهلة` | `pulsar.client.amqp_exchange.DEFAULT_TIMEOUT` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_هيرتبيت` | `pulsar.client.amqp_exchange.DEFAULT_HEARTBEAT` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_هيرتبيت_JOIN_مهلة` | `pulsar.client.amqp_exchange.DEFAULT_HEARTBEAT_JOIN_TIMEOUT` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_هيرتبيت_WAIT` | `pulsar.client.amqp_exchange.DEFAULT_HEARTBEAT_WAIT` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_يكستشانج_NAME` | `pulsar.client.amqp_exchange.DEFAULT_EXCHANGE_NAME` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_افتراضي_يكستشانج_TYPE` | `pulsar.client.amqp_exchange.DEFAULT_EXCHANGE_TYPE` | ثابت |
| `بولسار_كلينت_امقب_يكستشانج_فاكتوري_افتراضي_هيرتبيت` | `pulsar.client.amqp_exchange_factory.DEFAULT_HEARTBEAT` | ثابت |
| `بولسار_كلينت_ترانسبورت_توس_افتراضي_بولسار_TUS_CHUNK_SIZE` | `pulsar.client.transport.tus.DEFAULT_PULSAR_TUS_CHUNK_SIZE` | ثابت |
| `بولسار_كلينت_ترانسبورت_توس_بولسار_TUS_CHUNK_SIZE` | `pulsar.client.transport.tus.PULSAR_TUS_CHUNK_SIZE` | ثابت |
| `بولسار_كلينت_ترانسبورت_توس_بولسار_TUS_RETRY_DELAY` | `pulsar.client.transport.tus.PULSAR_TUS_RETRY_DELAY` | ثابت |
| `بولسار_كلينت_ترانسبورت_توس_بولسار_TUS_ريتريس` | `pulsar.client.transport.tus.PULSAR_TUS_RETRIES` | ثابت |
| `بولسار_كلينت_ترانسبورت_توس_بولسار_TUS_مهلة` | `pulsar.client.transport.tus.PULSAR_TUS_TIMEOUT` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_GET_SIZE_مهلة` | `pulsar.client.transport.curl.GET_SIZE_TIMEOUT` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_GET_فيليد_ميساج` | `pulsar.client.transport.curl.GET_FAILED_MESSAGE` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_MAX_ريديريكتس` | `pulsar.client.transport.curl.MAX_REDIRECTS` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_NO_SUCH_FILE_ميساج` | `pulsar.client.transport.curl.NO_SUCH_FILE_MESSAGE` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_POST_فيليد_ميساج` | `pulsar.client.transport.curl.POST_FAILED_MESSAGE` | ثابت |
| `بولسار_كلينت_ترانسبورت_كورل_بيكورل_ونافيلابل_ميساج` | `pulsar.client.transport.curl.PYCURL_UNAVAILABLE_MESSAGE` | ثابت |
| `بولسار_كلينت_ديستيناتيون_سوبميت_بريفيكس` | `pulsar.client.destination.SUBMIT_PREFIX` | ثابت |
| `بولسار_كلينت_ديكوراتورس_MAX_RETRY_COUNT` | `pulsar.client.decorators.MAX_RETRY_COUNT` | ثابت |
| `بولسار_كلينت_ديكوراتورس_RETRY_SLEEP_TIME` | `pulsar.client.decorators.RETRY_SLEEP_TIME` | ثابت |
| `بولسار_كلينت_ستاجينج_كوماند_فيرسيون_فيلينام` | `pulsar.client.staging.COMMAND_VERSION_FILENAME` | ثابت |
| `بولسار_كلينت_سيتوب_هاندلير_ريموت_بولسار_فيرسيون_PARAM` | `pulsar.client.setup_handler.REMOTE_PULSAR_VERSION_PARAM` | ثابت |
| `بولسار_كلينت_سيتوب_هاندلير_ريموت_سيستيم_بروبيرتي_بريفيكس` | `pulsar.client.setup_handler.REMOTE_SYSTEM_PROPERTY_PREFIX` | ثابت |
| `بولسار_كلينت_وتيل_افتراضي_اوتبوت_كوليكتيون_ريتريس` | `pulsar.client.util.DEFAULT_OUTPUT_COLLECTION_RETRIES` | ثابت |
| `بولسار_كلينت_وتيل_اوتبوت_كوليكتيون_RETRY_SLEEP` | `pulsar.client.util.OUTPUT_COLLECTION_RETRY_SLEEP` | ثابت |
| `بولسار_كلينت_وتيل_بوفير_SIZE` | `pulsar.client.util.BUFFER_SIZE` | ثابت |
| `بولسار_كلينت_وتيل_مونيتور_ستيل_NONE` | `pulsar.client.util.MonitorStyle.NONE` | ثابت |
| `بولسار_كلينت_وتيل_مونيتور_ستيل_باكجراوند` | `pulsar.client.util.MonitorStyle.BACKGROUND` | ثابت |
| `بولسار_كلينت_وتيل_مونيتور_ستيل_فوريجراوند` | `pulsar.client.util.MonitorStyle.FOREGROUND` | ثابت |
| `بولسار_كلينت_وتيل_يكسيست` | `pulsar.client.util.EEXIST` | ثابت |
| `بولسار_كلينت_وتيل_ينوينت` | `pulsar.client.util.ENOENT` | ثابت |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ_NOT_200` | `pulsar.client.exceptions.PulsarClientTransportError.NOT_200` | ثابت |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ_كونيكتيون_ريفوسيد` | `pulsar.client.exceptions.PulsarClientTransportError.CONNECTION_REFUSED` | ثابت |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ_مهلة` | `pulsar.client.exceptions.PulsarClientTransportError.TIMEOUT` | ثابت |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ_ونكنون` | `pulsar.client.exceptions.PulsarClientTransportError.UNKNOWN` | ثابت |
| `بولسار_كلينت_يكسيبتيونس_بولسار_كلينت_ترانسبورت_خطأ_ينفاليد_CODE_ميساج` | `pulsar.client.exceptions.PulsarClientTransportError.INVALID_CODE_MESSAGE` | ثابت |
| `بولسار_لوكس_NO_بيلوكفيل_ميساج` | `pulsar.locks.NO_PYLOCKFILE_MESSAGE` | ثابت |
| `بولسار_لوكس_TYPE_تشيكينج` | `pulsar.locks.TYPE_CHECKING` | ثابت |
| `بولسار_مين_HELP_APP_CONF_PATH` | `pulsar.main.HELP_APP_CONF_PATH` | ثابت |
| `بولسار_مين_HELP_APP_CONF_باسي64` | `pulsar.main.HELP_APP_CONF_BASE64` | ثابت |
| `بولسار_مين_HELP_INI_PATH` | `pulsar.main.HELP_INI_PATH` | ثابت |
| `بولسار_مين_HELP_إعداد_DIR` | `pulsar.main.HELP_CONFIG_DIR` | ثابت |
| `بولسار_مين_HELP_دايمونيز` | `pulsar.main.HELP_DAEMONIZE` | ثابت |
| `بولسار_مين_إعداد_بريفيكس` | `pulsar.main.CONFIG_PREFIX` | ثابت |
| `بولسار_مين_افتراضي_APP_YAML` | `pulsar.main.DEFAULT_APP_YAML` | ثابت |
| `بولسار_مين_افتراضي_INI` | `pulsar.main.DEFAULT_INI` | ثابت |
| `بولسار_مين_افتراضي_INI_APP` | `pulsar.main.DEFAULT_INI_APP` | ثابت |
| `بولسار_مين_افتراضي_PID` | `pulsar.main.DEFAULT_PID` | ثابت |
| `بولسار_مين_افتراضي_دايمون_LOG` | `pulsar.main.DEFAULT_DAEMON_LOG` | ثابت |
| `بولسار_مين_افتراضي_فيربوس` | `pulsar.main.DEFAULT_VERBOSE` | ثابت |
| `بولسار_مين_افتراضي_ماناجير` | `pulsar.main.DEFAULT_MANAGER` | ثابت |
| `بولسار_مين_بولسار_ROOT_DIR` | `pulsar.main.PULSAR_ROOT_DIR` | ثابت |
| `بولسار_مين_بولسار_إعداد_DIR` | `pulsar.main.PULSAR_CONFIG_DIR` | ثابت |
| `بولسار_مين_ريكويريس_دايمونيز_ميساج` | `pulsar.main.REQUIRES_DAEMONIZE_MESSAGE` | ثابت |
| `بولسار_وتيل_بوفير_SIZE` | `pulsar.util.BUFFER_SIZE` | ثابت |
