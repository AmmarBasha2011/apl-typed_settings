Last updated: 2026-12-04

# مكتبة typed_settings للغة APL

مكتبة typed_settings للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `typed_settings`.

## التثبيت

```
عمار مكتبة تحميل typed_settings
```

أو من داخل مشروعك:

```apl
استورد typed_settings
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `typed_settings`، فلازم تكون متسطبة:

```
pip install typed-settings
```

## الكلمات اللي بتضيفها

**250 عنصراً عربياً** (الدوال: 234، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تيبيد_سيتينجس_أنواع_جديد_نوع_ليك` | `typed_settings.types.NewTypeLike` | دالة |
| `تيبيد_سيتينجس_أنواع_خيار_معلومات` | `typed_settings.types.OptionInfo` | دالة |
| `تيبيد_سيتينجس_أنواع_سيكريت` | `typed_settings.types.Secret` | دالة |
| `تيبيد_سيتينجس_أنواع_سيكريت_جلب_سيكريت_قيمة` | `typed_settings.types.Secret.get_secret_value` | دالة |
| `تيبيد_سيتينجس_أنواع_سيكريت_ريبر` | `typed_settings.types.SecretRepr` | دالة |
| `تيبيد_سيتينجس_أنواع_سيكريت_نص` | `typed_settings.types.SecretStr` | دالة |
| `تيبيد_سيتينجس_أنواع_لوديد_سيتينجس` | `typed_settings.types.LoadedSettings` | دالة |
| `تيبيد_سيتينجس_أنواع_لوديد_قيمة` | `typed_settings.types.LoadedValue` | دالة |
| `تيبيد_سيتينجس_أنواع_لودير_ميتا` | `typed_settings.types.LoaderMeta` | دالة |
| `تيبيد_سيتينجس_أنواع_نيستيد_خيارات` | `typed_settings.types.NestedOptions` | دالة |
| `تيبيد_سيتينجس_أنواع_نيستيد_خيارات_هاندل_نيستيد` | `typed_settings.types.NestedOptions.handle_nested` | دالة |
| `تيبيد_سيتينجس_أنواع_نيستيد_خيارات_ينست_ور_لاشيء` | `typed_settings.types.NestedOptions.inst_or_none` | دالة |
| `تيبيد_سيتينجس_أنواع_نيستيد_خيارات_ينيت_بيانات` | `typed_settings.types.NestedOptions.init_data` | دالة |
| `تيبيد_سيتينجس_أنواع_هل_جديد_نوع` | `typed_settings.types.is_new_type` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_بروسيسور` | `typed_settings.processors.Processor` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_جينجا_بروسيسور` | `typed_settings.processors.JinjaProcessor` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_جينجا_بروسيسور_ريندير` | `typed_settings.processors.JinjaProcessor.render` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_جينجا_بروسيسور_هل_بوسيبلي_تيمبلات` | `typed_settings.processors.JinjaProcessor.is_possibly_template` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_فورمات_بروسيسور` | `typed_settings.processors.FormatProcessor` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_هاندل_راو` | `typed_settings.processors.handle_raw` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_هاندل_سكريبت` | `typed_settings.processors.handle_script` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_هاندل_وب` | `typed_settings.processors.handle_op` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_ورل_بروسيسور` | `typed_settings.processors.UrlProcessor` | دالة |
| `تيبيد_سيتينجس_بروسيسورس_ورل_هاندلير` | `typed_settings.processors.UrlHandler` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_تكرار_سيتينجس` | `typed_settings.dict_utils.iter_settings` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_جلب_مسار` | `typed_settings.dict_utils.get_path` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_حدّث_سيتينجس` | `typed_settings.dict_utils.update_settings` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_ضبط_مسار` | `typed_settings.dict_utils.set_path` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_فلات_2_نيستيد` | `typed_settings.dict_utils.flat2nested` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_ميرج_سيتينجس` | `typed_settings.dict_utils.merge_settings` | دالة |
| `تيبيد_سيتينجس_قاموس_وتيلس_هل_موتابل_تسلسل` | `typed_settings.dict_utils.is_mutable_sequence` | دالة |
| `تيبيد_سيتينجس_كلس_اترس_خيار` | `typed_settings.cls_attrs.option` | دالة |
| `تيبيد_سيتينجس_كلس_اترس_سيكريت` | `typed_settings.cls_attrs.secret` | دالة |
| `تيبيد_سيتينجس_كلس_اترس_كومبين` | `typed_settings.cls_attrs.combine` | دالة |
| `تيبيد_سيتينجس_كلس_اترس_يفولف` | `typed_settings.cls_attrs.evolve` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس` | `typed_settings.cls_utils.Attrs` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس_اسديكت` | `typed_settings.cls_utils.Attrs.asdict` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس_تشيك` | `typed_settings.cls_utils.Attrs.check` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس_تكرار_فيلدس` | `typed_settings.cls_utils.Attrs.iter_fields` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس_ريسولف_أنواع` | `typed_settings.cls_utils.Attrs.resolve_types` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_اترس_فيلدس_إلى_بارينت_كلاسيس` | `typed_settings.cls_utils.Attrs.fields_to_parent_classes` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك` | `typed_settings.cls_utils.Pydantic` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك_اسديكت` | `typed_settings.cls_utils.Pydantic.asdict` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك_تشيك` | `typed_settings.cls_utils.Pydantic.check` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك_تكرار_فيلدس` | `typed_settings.cls_utils.Pydantic.iter_fields` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك_ريسولف_أنواع` | `typed_settings.cls_utils.Pydantic.resolve_types` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_بيدانتيك_فيلدس_إلى_بارينت_كلاسيس` | `typed_settings.cls_utils.Pydantic.fields_to_parent_classes` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_جد_هاندلير` | `typed_settings.cls_utils.find_handler` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_جمّع_خيارات` | `typed_settings.cls_utils.group_options` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس` | `typed_settings.cls_utils.Dataclasses` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس_اسديكت` | `typed_settings.cls_utils.Dataclasses.asdict` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس_تشيك` | `typed_settings.cls_utils.Dataclasses.check` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس_تكرار_فيلدس` | `typed_settings.cls_utils.Dataclasses.iter_fields` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس_ريسولف_أنواع` | `typed_settings.cls_utils.Dataclasses.resolve_types` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_داتاكلاسيس_فيلدس_إلى_بارينت_كلاسيس` | `typed_settings.cls_utils.Dataclasses.fields_to_parent_classes` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_ديب_خيارات` | `typed_settings.cls_utils.deep_options` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_ريسولف_أنواع` | `typed_settings.cls_utils.resolve_types` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_ساف_هل_سوبكلاس` | `typed_settings.cls_utils.safe_is_subclass` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير` | `typed_settings.cls_utils.ClsHandler` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير_اسديكت` | `typed_settings.cls_utils.ClsHandler.asdict` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير_تشيك` | `typed_settings.cls_utils.ClsHandler.check` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير_تكرار_فيلدس` | `typed_settings.cls_utils.ClsHandler.iter_fields` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير_ريسولف_أنواع` | `typed_settings.cls_utils.ClsHandler.resolve_types` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_كلس_هاندلير_فيلدس_إلى_بارينت_كلاسيس` | `typed_settings.cls_utils.ClsHandler.fields_to_parent_classes` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_تسلسل` | `typed_settings.cls_utils.NestedSequence` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_تسلسل_هاندل_نيستيد` | `typed_settings.cls_utils.NestedSequence.handle_nested` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_تسلسل_ينست_ور_لاشيء` | `typed_settings.cls_utils.NestedSequence.inst_or_none` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_تسلسل_ينيت_بيانات` | `typed_settings.cls_utils.NestedSequence.init_data` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_خيارات` | `typed_settings.cls_utils.nested_options` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_مابينج` | `typed_settings.cls_utils.NestedMapping` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_مابينج_هاندل_نيستيد` | `typed_settings.cls_utils.NestedMapping.handle_nested` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_نيستيد_مابينج_ينست_ور_لاشيء` | `typed_settings.cls_utils.NestedMapping.inst_or_none` | دالة |
| `تيبيد_سيتينجس_كلس_وتيلس_هاندلير_يكسيستس` | `typed_settings.cls_utils.handler_exists` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير` | `typed_settings.cli_argparse.ArgparseHandler` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_جلب_سكالار_هاندليرس` | `typed_settings.cli_argparse.ArgparseHandler.get_scalar_handlers` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_هاندل_سكالار` | `typed_settings.cli_argparse.ArgparseHandler.handle_scalar` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_هاندل_صف` | `typed_settings.cli_argparse.ArgparseHandler.handle_tuple` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_هاندل_كوليكتيون` | `typed_settings.cli_argparse.ArgparseHandler.handle_collection` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_هاندل_ليتيرال` | `typed_settings.cli_argparse.ArgparseHandler.handle_literal` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ارجبارس_هاندلير_هاندل_مابينج` | `typed_settings.cli_argparse.ArgparseHandler.handle_mapping` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_بولين_وبتيونال_اكتيون` | `typed_settings.cli_argparse.BooleanOptionalAction` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_بولين_وبتيونال_اكتيون_فورمات_وساج` | `typed_settings.cli_argparse.BooleanOptionalAction.format_usage` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_قائمة_اكتيون` | `typed_settings.cli_argparse.ListAction` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_قاموس_عنصر_اكتيون` | `typed_settings.cli_argparse.DictItemAction` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_كلي` | `typed_settings.cli_argparse.cli` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ماك_بارسير` | `typed_settings.cli_argparse.make_parser` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_ناميسباك_2_سيتينجس` | `typed_settings.cli_argparse.namespace2settings` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_باتيرن` | `typed_settings.cli_argparse.handle_pattern` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_تاريخ` | `typed_settings.cli_argparse.handle_date` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_تاريخ_ووقت` | `typed_settings.cli_argparse.handle_datetime` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_سيكريت` | `typed_settings.cli_argparse.handle_secret` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_فرق_زمني` | `typed_settings.cli_argparse.handle_timedelta` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_مسار` | `typed_settings.cli_argparse.handle_path` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_ينوم_حسب_اسم` | `typed_settings.cli_argparse.handle_enum_by_name` | دالة |
| `تيبيد_سيتينجس_كلي_ارجبارس_هاندل_ينوم_حسب_قيمة` | `typed_settings.cli_argparse.handle_enum_by_value` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_TS_خيار` | `typed_settings.cli_click.TSOption` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_TS_خيار_قيمة_فروم_ينفار` | `typed_settings.cli_click.TSOption.value_from_envvar` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_باس_سيتينجس` | `typed_settings.cli_click.pass_settings` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_خيار_جمّع_فاكتوري` | `typed_settings.cli_click.OptionGroupFactory` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_خيار_جمّع_فاكتوري_جلب_جمّع_مزخرف` | `typed_settings.cli_click.OptionGroupFactory.get_group_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_خيار_جمّع_فاكتوري_جلب_خيار_مزخرف` | `typed_settings.cli_click.OptionGroupFactory.get_option_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_خيار_فاكتوري` | `typed_settings.cli_click.ClickOptionFactory` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_خيار_فاكتوري_جلب_جمّع_مزخرف` | `typed_settings.cli_click.ClickOptionFactory.get_group_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_خيار_فاكتوري_جلب_خيار_مزخرف` | `typed_settings.cli_click.ClickOptionFactory.get_option_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_خيارات` | `typed_settings.cli_click.click_options` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير` | `typed_settings.cli_click.ClickHandler` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_جلب_سكالار_هاندليرس` | `typed_settings.cli_click.ClickHandler.get_scalar_handlers` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_هاندل_سكالار` | `typed_settings.cli_click.ClickHandler.handle_scalar` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_هاندل_صف` | `typed_settings.cli_click.ClickHandler.handle_tuple` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_هاندل_كوليكتيون` | `typed_settings.cli_click.ClickHandler.handle_collection` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_هاندل_ليتيرال` | `typed_settings.cli_click.ClickHandler.handle_literal` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_كليك_هاندلير_هاندل_مابينج` | `typed_settings.cli_click.ClickHandler.handle_mapping` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_مزخرف_فاكتوري` | `typed_settings.cli_click.DecoratorFactory` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_مزخرف_فاكتوري_جلب_جمّع_مزخرف` | `typed_settings.cli_click.DecoratorFactory.get_group_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_مزخرف_فاكتوري_جلب_خيار_مزخرف` | `typed_settings.cli_click.DecoratorFactory.get_option_decorator` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_باتيرن` | `typed_settings.cli_click.handle_pattern` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_تاريخ` | `typed_settings.cli_click.handle_date` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_تاريخ_ووقت` | `typed_settings.cli_click.handle_datetime` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_سيكريت` | `typed_settings.cli_click.handle_secret` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_فرق_زمني` | `typed_settings.cli_click.handle_timedelta` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_ينوم_حسب_اسم` | `typed_settings.cli_click.handle_enum_by_name` | دالة |
| `تيبيد_سيتينجس_كلي_كليك_هاندل_ينوم_حسب_قيمة` | `typed_settings.cli_click.handle_enum_by_value` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_افتراضي_فاكتوري_سينتينيل` | `typed_settings.cli_utils.DefaultFactorySentinel` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_تشيك_يف_وبتيونال` | `typed_settings.cli_utils.check_if_optional` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_جلب_افتراضي` | `typed_settings.cli_utils.get_default` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نو_افتراضي_نوع` | `typed_settings.cli_utils.NoDefaultType` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_ارجس_ماكير` | `typed_settings.cli_utils.TypeArgsMaker` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_ارجس_ماكير_جلب_كوارجس` | `typed_settings.cli_utils.TypeArgsMaker.get_kwargs` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير` | `typed_settings.cli_utils.TypeHandler` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_جلب_سكالار_هاندليرس` | `typed_settings.cli_utils.TypeHandler.get_scalar_handlers` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_فونك` | `typed_settings.cli_utils.TypeHandlerFunc` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_هاندل_سكالار` | `typed_settings.cli_utils.TypeHandler.handle_scalar` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_هاندل_صف` | `typed_settings.cli_utils.TypeHandler.handle_tuple` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_هاندل_كوليكتيون` | `typed_settings.cli_utils.TypeHandler.handle_collection` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_هاندل_ليتيرال` | `typed_settings.cli_utils.TypeHandler.handle_literal` | دالة |
| `تيبيد_سيتينجس_كلي_وتيلس_نوع_هاندلير_هاندل_مابينج` | `typed_settings.cli_utils.TypeHandler.handle_mapping` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_TS_كونفيرتير` | `typed_settings.converters.TSConverter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_TS_كونفيرتير_جلب_ستروكتور_هوك` | `typed_settings.converters.TSConverter.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_TS_كونفيرتير_ستروكتور` | `typed_settings.converters.TSConverter.structure` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_TS_كونفيرتير_ميب_ابلي_سترليست_هوك` | `typed_settings.converters.TSConverter.maybe_apply_strlist_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_أي` | `typed_settings.converters.to_any` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_باتيرن` | `typed_settings.converters.to_pattern` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_بيدانتيك_سيكريتبيتيس` | `typed_settings.converters.to_pydantic_secretbytes` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_بيدانتيك_سيكريتستر` | `typed_settings.converters.to_pydantic_secretstr` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_تاريخ` | `typed_settings.converters.to_date` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_تاريخ_ووقت` | `typed_settings.converters.to_datetime` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_ريسولفيد_مسار` | `typed_settings.converters.to_resolved_path` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_فرق_زمني` | `typed_settings.converters.to_timedelta` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_مسار` | `typed_settings.converters.to_path` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_منطقي` | `typed_settings.converters.to_bool` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_نوع` | `typed_settings.converters.to_type` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_ينوم_حسب_اسم` | `typed_settings.converters.to_enum_by_name` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_إلى_ينوم_حسب_قيمة` | `typed_settings.converters.to_enum_by_value` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اتحاد_هوك_فاكتوري` | `typed_settings.converters.UnionHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اتحاد_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.UnionHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اتحاد_هوك_فاكتوري_طابق` | `typed_settings.converters.UnionHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اترس_هوك_فاكتوري` | `typed_settings.converters.AttrsHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اترس_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.AttrsHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_اترس_هوك_فاكتوري_طابق` | `typed_settings.converters.AttrsHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_افتراضي_كونفيرتير` | `typed_settings.converters.default_converter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_بيدانتيك_هوك_فاكتوري` | `typed_settings.converters.PydanticHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_بيدانتيك_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.PydanticHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_بيدانتيك_هوك_فاكتوري_طابق` | `typed_settings.converters.PydanticHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_جلب_افتراضي_تس_كونفيرتير` | `typed_settings.converters.get_default_ts_converter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_جلب_افتراضي_ستروكتور_هوكس` | `typed_settings.converters.get_default_structure_hooks` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_جلب_افتراضي_كاترس_كونفيرتير` | `typed_settings.converters.get_default_cattrs_converter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_جلب_مسار_كونفيرتير_فروم` | `typed_settings.converters.get_path_converter_from` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_داتاكلاسيس_هوك_فاكتوري` | `typed_settings.converters.DataclassesHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_داتاكلاسيس_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.DataclassesHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_داتاكلاسيس_هوك_فاكتوري_طابق` | `typed_settings.converters.DataclassesHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_اترس_هوك_فاكتوري` | `typed_settings.converters.register_attrs_hook_factory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_بيدانتيك_هوك_فاكتوري` | `typed_settings.converters.register_pydantic_hook_factory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_داتاكلاسيس_هوك_فاكتوري` | `typed_settings.converters.register_dataclasses_hook_factory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_سترليست_هوك` | `typed_settings.converters.register_strlist_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_سيكريت_هوك` | `typed_settings.converters.register_secret_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ريجيستير_مابينجبروكسي_هوك` | `typed_settings.converters.register_mappingproxy_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_سيكريت_هوك_فاكتوري` | `typed_settings.converters.SecretHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_سيكريت_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.SecretHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_سيكريت_هوك_فاكتوري_طابق` | `typed_settings.converters.SecretHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_صف_هوك_فاكتوري` | `typed_settings.converters.TupleHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_صف_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.TupleHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_صف_هوك_فاكتوري_طابق` | `typed_settings.converters.TupleHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ضبط_هوك_فاكتوري` | `typed_settings.converters.SetHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ضبط_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.SetHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ضبط_هوك_فاكتوري_طابق` | `typed_settings.converters.SetHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_فرق_زمني_إلى_نص` | `typed_settings.converters.timedelta_to_str` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_فروزين_ضبط_هوك_فاكتوري` | `typed_settings.converters.FrozenSetHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_فروزين_ضبط_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.FrozenSetHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_فروزين_ضبط_هوك_فاكتوري_طابق` | `typed_settings.converters.FrozenSetHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قائمة_هوك_فاكتوري` | `typed_settings.converters.ListHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قائمة_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.ListHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قائمة_هوك_فاكتوري_طابق` | `typed_settings.converters.ListHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قاموس_هوك_فاكتوري` | `typed_settings.converters.DictHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قاموس_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.DictHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_قاموس_هوك_فاكتوري_طابق` | `typed_settings.converters.DictHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_كونفيرتير` | `typed_settings.converters.Converter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_كونفيرتير_جلب_ستروكتور_هوك` | `typed_settings.converters.Converter.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_كونفيرتير_ستروكتور` | `typed_settings.converters.Converter.structure` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ليتيرال_هوك_فاكتوري` | `typed_settings.converters.LiteralHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ليتيرال_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.LiteralHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_ليتيرال_هوك_فاكتوري_طابق` | `typed_settings.converters.LiteralHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_مابينج_بروكسي_نوع_هوك_فاكتوري` | `typed_settings.converters.MappingProxyTypeHookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_مابينج_بروكسي_نوع_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.MappingProxyTypeHookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_مابينج_بروكسي_نوع_هوك_فاكتوري_طابق` | `typed_settings.converters.MappingProxyTypeHookFactory.match` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_مسار_كونفيرتير` | `typed_settings.converters.PathConverter` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_مسار_كونفيرتير_تشدير` | `typed_settings.converters.PathConverter.chdir` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_هوك_فاكتوري` | `typed_settings.converters.HookFactory` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_هوك_فاكتوري_جلب_ستروكتور_هوك` | `typed_settings.converters.HookFactory.get_structure_hook` | دالة |
| `تيبيد_سيتينجس_كونفيرتيرس_هوك_فاكتوري_طابق` | `typed_settings.converters.HookFactory.match` | دالة |
| `تيبيد_سيتينجس_لوديرس_بيثون_فورمات` | `typed_settings.loaders.PythonFormat` | دالة |
| `تيبيد_سيتينجس_لوديرس_بيثون_فورمات_إلى_لوير` | `typed_settings.loaders.PythonFormat.to_lower` | دالة |
| `تيبيد_سيتينجس_لوديرس_تومل_فورمات` | `typed_settings.loaders.TomlFormat` | دالة |
| `تيبيد_سيتينجس_لوديرس_جسون_فورمات` | `typed_settings.loaders.JsonFormat` | دالة |
| `تيبيد_سيتينجس_لوديرس_دوت_ينف_لودير` | `typed_settings.loaders.DotEnvLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_دوت_ينف_لودير_جلب_ينفار` | `typed_settings.loaders.DotEnvLoader.get_envvar` | دالة |
| `تيبيد_سيتينجس_لوديرس_قاموس_لودير` | `typed_settings.loaders.DictLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_كلين_سيتينجس` | `typed_settings.loaders.clean_settings` | دالة |
| `تيبيد_سيتينجس_لوديرس_لودير` | `typed_settings.loaders.Loader` | دالة |
| `تيبيد_سيتينجس_لوديرس_ملف_فورمات` | `typed_settings.loaders.FileFormat` | دالة |
| `تيبيد_سيتينجس_لوديرس_ملف_لودير` | `typed_settings.loaders.FileLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_واحد_باسورد_لودير` | `typed_settings.loaders.OnePasswordLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_يامل_فورمات` | `typed_settings.loaders.YamlFormat` | دالة |
| `تيبيد_سيتينجس_لوديرس_ينستانك_لودير` | `typed_settings.loaders.InstanceLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_ينف_لودير` | `typed_settings.loaders.EnvLoader` | دالة |
| `تيبيد_سيتينجس_لوديرس_ينف_لودير_جلب_ينفار` | `typed_settings.loaders.EnvLoader.get_envvar` | دالة |
| `تيبيد_سيتينجس_ميبي_بلوجين` | `typed_settings.mypy.plugin` | دالة |
| `تيبيد_سيتينجس_ميبي_مي_بلوجين` | `typed_settings.mypy.MyPlugin` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_إعداد_ملف_حمّل_خطأ` | `typed_settings.exceptions.ConfigFileLoadError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_إعداد_ملف_نوت_فاوند_خطأ` | `typed_settings.exceptions.ConfigFileNotFoundError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_تس_خطأ` | `typed_settings.exceptions.TsError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_ونكنون_فورمات_خطأ` | `typed_settings.exceptions.UnknownFormatError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_ينفاليد_خيارات_خطأ` | `typed_settings.exceptions.InvalidOptionsError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_ينفاليد_سيتينجس_خطأ` | `typed_settings.exceptions.InvalidSettingsError` | دالة |
| `تيبيد_سيتينجس_يكسيبتيونس_ينفاليد_قيمة_خطأ` | `typed_settings.exceptions.InvalidValueError` | دالة |
| `تيبيد_سيتينجس_أنواع_TYPE_تشيكينج` | `typed_settings.types.TYPE_CHECKING` | ثابت |
| `تيبيد_سيتينجس_أنواع_سيكريت_REPR` | `typed_settings.types.SECRET_REPR` | ثابت |
| `تيبيد_سيتينجس_بروسيسورس_TYPE_تشيكينج` | `typed_settings.processors.TYPE_CHECKING` | ثابت |
| `تيبيد_سيتينجس_كلس_اترس_TYPE_تشيكينج` | `typed_settings.cls_attrs.TYPE_CHECKING` | ثابت |
| `تيبيد_سيتينجس_كلي_ارجبارس_TYPE_تشيكينج` | `typed_settings.cli_argparse.TYPE_CHECKING` | ثابت |
| `تيبيد_سيتينجس_كلي_ارجبارس_سيكريت_REPR` | `typed_settings.cli_argparse.SECRET_REPR` | ثابت |
| `تيبيد_سيتينجس_كلي_ارجبارس_ميتاداتا_KEY` | `typed_settings.cli_argparse.METADATA_KEY` | ثابت |
| `تيبيد_سيتينجس_كلي_كليك_META_KEY` | `typed_settings.cli_click.META_KEY` | ثابت |
| `تيبيد_سيتينجس_كلي_كليك_سيتينجس_افتراضي_ARG` | `typed_settings.cli_click.SETTINGS_DEFAULT_ARG` | ثابت |
| `تيبيد_سيتينجس_كلي_كليك_سيكريت_REPR` | `typed_settings.cli_click.SECRET_REPR` | ثابت |
| `تيبيد_سيتينجس_كلي_كليك_ميتاداتا_KEY` | `typed_settings.cli_click.METADATA_KEY` | ثابت |
| `تيبيد_سيتينجس_كونستانتس_CLICK_ميتاداتا_KEY` | `typed_settings.constants.CLICK_METADATA_KEY` | ثابت |
| `تيبيد_سيتينجس_كونستانتس_ارجبارس_ميتاداتا_KEY` | `typed_settings.constants.ARGPARSE_METADATA_KEY` | ثابت |
| `تيبيد_سيتينجس_كونستانتس_سيكريت_REPR` | `typed_settings.constants.SECRET_REPR` | ثابت |
| `تيبيد_سيتينجس_كونستانتس_ميتاداتا_KEY` | `typed_settings.constants.METADATA_KEY` | ثابت |
| `تيبيد_سيتينجس_كونفيرتيرس_TYPE_تشيكينج` | `typed_settings.converters.TYPE_CHECKING` | ثابت |
