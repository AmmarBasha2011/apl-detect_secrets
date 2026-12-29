Last updated: 2026-12-02

# مكتبة detect_secrets للغة APL

كشف الأسرار في الشيفرة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `detect_secrets`.

## التثبيت

```
عمار مكتبة تحميل detect_secrets
```

أو من داخل مشروعك:

```apl
استورد detect_secrets
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `detect_secrets`، فلازم تكون متسطبة:

```
pip install detect-secrets
```

## الكلمات اللي بتضيفها

**278 عنصراً عربياً** (الدوال: 264، الثوابت: 14).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ديتكت_سيكرتس_أنواع_سيكريت_كونتيكست` | `detect_secrets.types.SecretContext` | دالة |
| `ديتكت_سيكرتس_أنواع_سيلف_اوار_كالابل` | `detect_secrets.types.SelfAwareCallable` | دالة |
| `ديتكت_سيكرتس_أنواع_ناميد_IO` | `detect_secrets.types.NamedIO` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_اجريجاتور` | `detect_secrets.audit.analytics.StatisticsAggregator` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_اجريجاتور_جسون` | `detect_secrets.audit.analytics.StatisticsAggregator.json` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_اجريجاتور_ريكورد_سيكريت` | `detect_secrets.audit.analytics.StatisticsAggregator.record_secret` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_كاونتير` | `detect_secrets.audit.analytics.StatisticsCounter` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_كاونتير_جسون` | `detect_secrets.audit.analytics.StatisticsCounter.json` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_كاونتير_كالكولات_بريسيسيون` | `detect_secrets.audit.analytics.StatisticsCounter.calculate_precision` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_إحصاءات_كاونتير_كالكولات_ريكال` | `detect_secrets.audit.analytics.StatisticsCounter.calculate_recall` | دالة |
| `ديتكت_سيكرتس_اوديت_اناليتيكس_كالكولات_إحصاءات_فور_باسيلين` | `detect_secrets.audit.analytics.calculate_statistics_for_baseline` | دالة |
| `ديتكت_سيكرتس_اوديت_اوديت_اوديت_باسيلين` | `detect_secrets.audit.audit.audit_baseline` | دالة |
| `ديتكت_سيكرتس_اوديت_ريبورت_جلب_بريوريتيزيد_فيريفيد_نتيجة` | `detect_secrets.audit.report.get_prioritized_verified_result` | دالة |
| `ديتكت_سيكرتس_اوديت_ريبورت_جينيرات_ريبورت` | `detect_secrets.audit.report.generate_report` | دالة |
| `ديتكت_سيكرتس_اوديت_ريبورت_سيكريت_كلاس_إلى_برينت` | `detect_secrets.audit.report.SecretClassToPrint` | دالة |
| `ديتكت_سيكرتس_اوديت_ريبورت_سيكريت_كلاس_إلى_برينت_فروم_كلاس` | `detect_secrets.audit.report.SecretClassToPrint.from_class` | دالة |
| `ديتكت_سيكرتس_اوديت_كومبار_كومبار_باسيلينيس` | `detect_secrets.audit.compare.compare_baselines` | دالة |
| `ديتكت_سيكرتس_اوديت_كومون_جلب_باسيلين_فروم_ملف` | `detect_secrets.audit.common.get_baseline_from_file` | دالة |
| `ديتكت_سيكرتس_اوديت_كومون_جلب_راو_سيكريت_فروم_ملف` | `detect_secrets.audit.common.get_raw_secret_from_file` | دالة |
| `ديتكت_سيكرتس_اوديت_كومون_جلب_راو_سيكريتس_فروم_ملف` | `detect_secrets.audit.common.get_raw_secrets_from_file` | دالة |
| `ديتكت_سيكرتس_اوديت_كومون_سطر_جيتير` | `detect_secrets.audit.common.LineGetter` | دالة |
| `ديتكت_سيكرتس_اوديت_كومون_سطر_جيتير_افتح_ملف` | `detect_secrets.audit.common.LineGetter.open_file` | دالة |
| `ديتكت_سيكرتس_اوديت_مكرر_بيديريكتيونال_مكرر` | `detect_secrets.audit.iterator.BidirectionalIterator` | دالة |
| `ديتكت_سيكرتس_اوديت_مكرر_بيديريكتيونال_مكرر_التالي` | `detect_secrets.audit.iterator.BidirectionalIterator.next` | دالة |
| `ديتكت_سيكرتس_اوديت_مكرر_بيديريكتيونال_مكرر_ستيب_باك_عند_التالي_يتيراتيون` | `detect_secrets.audit.iterator.BidirectionalIterator.step_back_on_next_iteration` | دالة |
| `ديتكت_سيكرتس_اوديت_مكرر_بيديريكتيونال_مكرر_كان_ستيب_باك` | `detect_secrets.audit.iterator.BidirectionalIterator.can_step_back` | دالة |
| `ديتكت_سيكرتس_اوديت_مكرر_جلب_سيكريت_مكرر` | `detect_secrets.audit.iterator.get_secret_iterator` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_امسح_سكرين` | `detect_secrets.audit.io.clear_screen` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_برينت_خطأ` | `detect_secrets.audit.io.print_error` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_برينت_سيكريت_نوت_فاوند` | `detect_secrets.audit.io.print_secret_not_found` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_برينت_كونتيكست` | `detect_secrets.audit.io.print_context` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_برينت_ميساج` | `detect_secrets.audit.io.print_message` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_جلب_وسير_ديسيسيون` | `detect_secrets.audit.io.get_user_decision` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_وسير_برومبت` | `detect_secrets.audit.io.UserPrompt` | دالة |
| `ديتكت_سيكرتس_اوديت_يو_ينبوت_خيارات` | `detect_secrets.audit.io.InputOptions` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_بارس_ارجس` | `detect_secrets.pre_commit_hook.parse_args` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_بريتي_برينت_دياجنوستيكس` | `detect_secrets.pre_commit_hook.pretty_print_diagnostics` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_ريس_استثناء_يف_باسيلين_ملف_يس_ونستاجيد` | `detect_secrets.pre_commit_hook.raise_exception_if_baseline_file_is_unstaged` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_شاولد_حدّث_باسيلين` | `detect_secrets.pre_commit_hook.should_update_baseline` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_مين` | `detect_secrets.pre_commit_hook.main` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين` | `detect_secrets.plugins.base.BasePlugin` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين_اناليز_سطر` | `detect_secrets.plugins.base.BasePlugin.analyze_line` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين_اناليز_نص` | `detect_secrets.plugins.base.BasePlugin.analyze_string` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين_جسون` | `detect_secrets.plugins.base.BasePlugin.json` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين_فورمات_سكان_نتيجة` | `detect_secrets.plugins.base.BasePlugin.format_scan_result` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_أساس_بلوجين_فيريفي` | `detect_secrets.plugins.base.BasePlugin.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_ريجيكس_باسيد_ديتيكتور` | `detect_secrets.plugins.base.RegexBasedDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_ريجيكس_باسيد_ديتيكتور_اناليز_نص` | `detect_secrets.plugins.base.RegexBasedDetector.analyze_string` | دالة |
| `ديتكت_سيكرتس_بلوجينس_أساس_ريجيكس_باسيد_ديتيكتور_بويلد_اسيجنمينت_ريجيكس` | `detect_secrets.plugins.base.RegexBasedDetector.build_assignment_regex` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ارتيفاكتوري_ارتيفاكتوري_ديتيكتور` | `detect_secrets.plugins.artifactory.ArtifactoryDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ازور_ستوراج_مفتاح_ازور_ستوراج_مفتاح_ديتيكتور` | `detect_secrets.plugins.azure_storage_key.AzureStorageKeyDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_اوس_AWS_مفتاح_ديتيكتور` | `detect_secrets.plugins.aws.AWSKeyDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_اوس_AWS_مفتاح_ديتيكتور_فيريفي` | `detect_secrets.plugins.aws.AWSKeyDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_اوس_جلب_سيكريت_اكسيس_مفاتيح` | `detect_secrets.plugins.aws.get_secret_access_keys` | دالة |
| `ديتكت_سيكرتس_بلوجينس_اوس_فيريفي_اوس_سيكريت_اكسيس_مفتاح` | `detect_secrets.plugins.aws.verify_aws_secret_access_key` | دالة |
| `ديتكت_سيكرتس_بلوجينس_باسيك_اوث_باسيك_اوث_ديتيكتور` | `detect_secrets.plugins.basic_auth.BasicAuthDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_بريفات_مفتاح_بريفات_مفتاح_ديتيكتور` | `detect_secrets.plugins.private_key.PrivateKeyDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_بيبي_توكين_بيبي_توكين_ديتيكتور` | `detect_secrets.plugins.pypi_token.PypiTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_تويليو_تويليو_مفتاح_ديتيكتور` | `detect_secrets.plugins.twilio.TwilioKeyDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_تيليجرام_توكين_تيليجرام_بوت_توكين_ديتيكتور` | `detect_secrets.plugins.telegram_token.TelegramBotTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_تيليجرام_توكين_تيليجرام_بوت_توكين_ديتيكتور_فيريفي` | `detect_secrets.plugins.telegram_token.TelegramBotTokenDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_جوت_جوت_توكين_ديتيكتور` | `detect_secrets.plugins.jwt.JwtTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_جوت_جوت_توكين_ديتيكتور_اناليز_نص` | `detect_secrets.plugins.jwt.JwtTokenDetector.analyze_string` | دالة |
| `ديتكت_سيكرتس_بلوجينس_جوت_جوت_توكين_ديتيكتور_يس_فورمالي_فاليد` | `detect_secrets.plugins.jwt.JwtTokenDetector.is_formally_valid` | دالة |
| `ديتكت_سيكرتس_بلوجينس_جيتلاب_توكين_جيت_لاب_توكين_ديتيكتور` | `detect_secrets.plugins.gitlab_token.GitLabTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_جيثوب_توكين_جيت_هوب_توكين_ديتيكتور` | `detect_secrets.plugins.github_token.GitHubTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ديسكورد_ديسكورد_بوت_توكين_ديتيكتور` | `detect_secrets.plugins.discord.DiscordBotTokenDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ستريب_ستريب_ديتيكتور` | `detect_secrets.plugins.stripe.StripeDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ستريب_ستريب_ديتيكتور_فيريفي` | `detect_secrets.plugins.stripe.StripeDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سكوار_وث_سكوار_O_اوث_ديتيكتور` | `detect_secrets.plugins.square_oauth.SquareOAuthDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سلاك_سلاك_ديتيكتور` | `detect_secrets.plugins.slack.SlackDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سلاك_سلاك_ديتيكتور_فيريفي` | `detect_secrets.plugins.slack.SlackDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سوفتلير_جد_وسيرنام` | `detect_secrets.plugins.softlayer.find_username` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سوفتلير_سوفتلير_ديتيكتور` | `detect_secrets.plugins.softlayer.SoftlayerDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سوفتلير_سوفتلير_ديتيكتور_فيريفي` | `detect_secrets.plugins.softlayer.SoftlayerDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سوفتلير_فيريفي_سوفتلير_مفتاح` | `detect_secrets.plugins.softlayer.verify_softlayer_key` | دالة |
| `ديتكت_سيكرتس_بلوجينس_سيندجريد_سيند_جريد_ديتيكتور` | `detect_secrets.plugins.sendgrid.SendGridDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كلاودانت_جد_اكاونت` | `detect_secrets.plugins.cloudant.find_account` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كلاودانت_فيريفي_كلاودانت_مفتاح` | `detect_secrets.plugins.cloudant.verify_cloudant_key` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كلاودانت_كلاودانت_ديتيكتور` | `detect_secrets.plugins.cloudant.CloudantDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كلاودانت_كلاودانت_ديتيكتور_فيريفي` | `detect_secrets.plugins.cloudant.CloudantDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كيورد_كيورد_ديتيكتور` | `detect_secrets.plugins.keyword.KeywordDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كيورد_كيورد_ديتيكتور_اناليز_سطر` | `detect_secrets.plugins.keyword.KeywordDetector.analyze_line` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كيورد_كيورد_ديتيكتور_اناليز_نص` | `detect_secrets.plugins.keyword.KeywordDetector.analyze_string` | دالة |
| `ديتكت_سيكرتس_بلوجينس_كيورد_كيورد_ديتيكتور_جسون` | `detect_secrets.plugins.keyword.KeywordDetector.json` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ميلتشيمب_ميلتشيمب_ديتيكتور` | `detect_secrets.plugins.mailchimp.MailchimpDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_ميلتشيمب_ميلتشيمب_ديتيكتور_فيريفي` | `detect_secrets.plugins.mailchimp.MailchimpDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_نبم_نبم_ديتيكتور` | `detect_secrets.plugins.npm.NpmDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_أساس_64_هيغ_ينتروبي_نص` | `detect_secrets.plugins.high_entropy_strings.Base64HighEntropyString` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_اناليز_سطر` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.analyze_line` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_اناليز_نص` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.analyze_string` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_جسون` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.json` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_فورمات_سكان_نتيجة` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.format_scan_result` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_كالكولات_شانون_ينتروبي` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.calculate_shannon_entropy` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيغ_ينتروبي_سترينجس_بلوجين_نون_كوتيد_نص_ريجيكس` | `detect_secrets.plugins.high_entropy_strings.HighEntropyStringsPlugin.non_quoted_string_regex` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيكس_هيغ_ينتروبي_نص` | `detect_secrets.plugins.high_entropy_strings.HexHighEntropyString` | دالة |
| `ديتكت_سيكرتس_بلوجينس_هيغ_ينتروبي_سترينجس_هيكس_هيغ_ينتروبي_نص_كالكولات_شانون_ينتروبي` | `detect_secrets.plugins.high_entropy_strings.HexHighEntropyString.calculate_shannon_entropy` | دالة |
| `ديتكت_سيكرتس_بلوجينس_وبيني_افتح_AI_ديتيكتور` | `detect_secrets.plugins.openai.OpenAIDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يب_بوبليك_IP_بوبليك_ديتيكتور` | `detect_secrets.plugins.ip_public.IPPublicDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كلاود_يام_فيريفي_كلاود_يام_ابي_مفتاح` | `detect_secrets.plugins.ibm_cloud_iam.verify_cloud_iam_api_key` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كلاود_يام_يبم_كلاود_يام_ديتيكتور` | `detect_secrets.plugins.ibm_cloud_iam.IbmCloudIamDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كلاود_يام_يبم_كلاود_يام_ديتيكتور_فيريفي` | `detect_secrets.plugins.ibm_cloud_iam.IbmCloudIamDetector.verify` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_إنشاء_سيجناتور_مفتاح` | `detect_secrets.plugins.ibm_cos_hmac.createSignatureKey` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_جد_اكسيس_مفتاح_يد` | `detect_secrets.plugins.ibm_cos_hmac.find_access_key_id` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_فيريفي_يبم_كوس_هماك_كريدينتيالس` | `detect_secrets.plugins.ibm_cos_hmac.verify_ibm_cos_hmac_credentials` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_كويري_يبم_كوس_هماك` | `detect_secrets.plugins.ibm_cos_hmac.query_ibm_cos_hmac` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_هاش` | `detect_secrets.plugins.ibm_cos_hmac.hash` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_يبم_كوس_هماك_ديتيكتور` | `detect_secrets.plugins.ibm_cos_hmac.IbmCosHmacDetector` | دالة |
| `ديتكت_سيكرتس_بلوجينس_يبم_كوس_هماك_يبم_كوس_هماك_ديتيكتور_فيريفي` | `detect_secrets.plugins.ibm_cos_hmac.IbmCosHmacDetector.verify` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_أساس_أساس_ترانسفورمير` | `detect_secrets.transformers.base.BaseTransformer` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_أساس_أساس_ترانسفورمير_بارس_ملف` | `detect_secrets.transformers.base.BaseTransformer.parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_أساس_أساس_ترانسفورمير_شاولد_بارس_ملف` | `detect_secrets.transformers.base.BaseTransformer.should_parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_إعداد_ملف_ترانسفورمير` | `detect_secrets.transformers.config.ConfigFileTransformer` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_إعداد_ملف_ترانسفورمير_بارس_ملف` | `detect_secrets.transformers.config.ConfigFileTransformer.parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_إعداد_ملف_ترانسفورمير_شاولد_بارس_ملف` | `detect_secrets.transformers.config.ConfigFileTransformer.should_parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يجير_إعداد_ملف_ترانسفورمير` | `detect_secrets.transformers.config.EagerConfigFileTransformer` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يجير_إعداد_ملف_ترانسفورمير_بارس_ملف` | `detect_secrets.transformers.config.EagerConfigFileTransformer.parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يجير_إعداد_ملف_ترانسفورمير_شاولد_بارس_ملف` | `detect_secrets.transformers.config.EagerConfigFileTransformer.should_parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يفيسينت_بارسينج_خطأ` | `detect_secrets.transformers.config.EfficientParsingError` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يفيسينت_بارسينج_خطأ_ألحق` | `detect_secrets.transformers.config.EfficientParsingError.append` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_إعداد_يني_ملف_بارسير` | `detect_secrets.transformers.config.IniFileParser` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_جلب_ترانسفورميد_ملف` | `detect_secrets.transformers.get_transformed_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_ترانسفورمير` | `detect_secrets.transformers.yaml.YAMLTransformer` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_ترانسفورمير_بارس_ملف` | `detect_secrets.transformers.yaml.YAMLTransformer.parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_ترانسفورمير_شاولد_بارس_ملف` | `detect_secrets.transformers.yaml.YAMLTransformer.should_parse_file` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_قيمة` | `detect_secrets.transformers.yaml.YAMLValue` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_ملف_بارسير` | `detect_secrets.transformers.yaml.YAMLFileParser` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يامل_YAML_ملف_بارسير_جسون` | `detect_secrets.transformers.yaml.YAMLFileParser.json` | دالة |
| `ديتكت_سيكرتس_ترانسفورميرس_يكسيبتيونس_بارسينج_خطأ` | `detect_secrets.transformers.exceptions.ParsingError` | دالة |
| `ديتكت_سيكرتس_سيتينجس_افتراضي_سيتينجس` | `detect_secrets.settings.default_settings` | دالة |
| `ديتكت_سيكرتس_سيتينجس_ترانسينت_سيتينجس` | `detect_secrets.settings.transient_settings` | دالة |
| `ديتكت_سيكرتس_سيتينجس_ذاكرة_مؤقتة_بوست` | `detect_secrets.settings.cache_bust` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس` | `detect_secrets.settings.Settings` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_امسح` | `detect_secrets.settings.Settings.clear` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_جسون` | `detect_secrets.settings.Settings.json` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_ديسابل_بلوجينس` | `detect_secrets.settings.Settings.disable_plugins` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_ديسابل_فيلتيرس` | `detect_secrets.settings.Settings.disable_filters` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_ضبط` | `detect_secrets.settings.Settings.set` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_كونفيجور_بلوجينس` | `detect_secrets.settings.Settings.configure_plugins` | دالة |
| `ديتكت_سيكرتس_سيتينجس_سيتينجس_كونفيجور_فيلتيرس` | `detect_secrets.settings.Settings.configure_filters` | دالة |
| `ديتكت_سيكرتس_سيتينجس_كونفيجور_سيتينجس_فروم_باسيلين` | `detect_secrets.settings.configure_settings_from_baseline` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_الوليست_يس_سطر_الوليستيد` | `detect_secrets.filters.allowlist.is_line_allowlisted` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_جيبيريش_شاولد_استثناء_سيكريت` | `detect_secrets.filters.gibberish.should_exclude_secret` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_جيبيريش_يس_فيتور_ينابليد` | `detect_secrets.filters.gibberish.is_feature_enabled` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_جيبيريش_ينيتياليز` | `detect_secrets.filters.gibberish.initialize` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_ريجيكس_شاولد_استثناء_سطر` | `detect_secrets.filters.regex.should_exclude_line` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_ريجيكس_شاولد_استثناء_سيكريت` | `detect_secrets.filters.regex.should_exclude_secret` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_ريجيكس_شاولد_استثناء_ملف` | `detect_secrets.filters.regex.should_exclude_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_كومون_يس_باسيلين_ملف` | `detect_secrets.filters.common.is_baseline_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_كومون_يس_يجنوريد_دوي_إلى_فيريفيكاتيون_بوليسيس` | `detect_secrets.filters.common.is_ignored_due_to_verification_policies` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_كومون_يس_ينفاليد_ملف` | `detect_secrets.filters.common.is_invalid_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_بريفيكسيد_ويث_دولار_سيجن` | `detect_secrets.filters.heuristic.is_prefixed_with_dollar_sign` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_بوتينتيال_ويد` | `detect_secrets.filters.heuristic.is_potential_uuid` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_تيمبلاتيد_سيكريت` | `detect_secrets.filters.heuristic.is_templated_secret` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_سواجير_ملف` | `detect_secrets.filters.heuristic.is_swagger_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_سيكوينتيال_نص` | `detect_secrets.filters.heuristic.is_sequential_string` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_قفل_ملف` | `detect_secrets.filters.heuristic.is_lock_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_ليكيلي_يد_نص` | `detect_secrets.filters.heuristic.is_likely_id_string` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_نوت_الفانوميريك_نص` | `detect_secrets.filters.heuristic.is_not_alphanumeric_string` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_نون_نص_ملف` | `detect_secrets.filters.heuristic.is_non_text_file` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_هيوريستيك_يس_ينديريكت_ريفيرينك` | `detect_secrets.filters.heuristic.is_indirect_reference` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_وتيل_جلب_كالير_مسار` | `detect_secrets.filters.util.get_caller_path` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_وتيل_كومبوت_ملف_هاش` | `detect_secrets.filters.util.compute_file_hash` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_وردليست_شاولد_استثناء_سيكريت` | `detect_secrets.filters.wordlist.should_exclude_secret` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_وردليست_يس_فيتور_ينابليد` | `detect_secrets.filters.wordlist.is_feature_enabled` | دالة |
| `ديتكت_سيكرتس_فيلتيرس_وردليست_ينيتياليز` | `detect_secrets.filters.wordlist.initialize` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_إنشاء` | `detect_secrets.core.baseline.create` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_حمّل` | `detect_secrets.core.baseline.load` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_حمّل_فروم_ملف` | `detect_secrets.core.baseline.load_from_file` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_ساف_إلى_ملف` | `detect_secrets.core.baseline.save_to_file` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_فورمات_فور_اوتبوت` | `detect_secrets.core.baseline.format_for_output` | دالة |
| `ديتكت_سيكرتس_كور_باسيلين_وبجراد` | `detect_secrets.core.baseline.upgrade` | دالة |
| `ديتكت_سيكرتس_كور_بلوجينس_وتيل_جلب_بلوجينس_فروم_ملف` | `detect_secrets.core.plugins.util.get_plugins_from_file` | دالة |
| `ديتكت_سيكرتس_كور_بلوجينس_وتيل_جلب_بلوجينس_فروم_مودول` | `detect_secrets.core.plugins.util.get_plugins_from_module` | دالة |
| `ديتكت_سيكرتس_كور_بلوجينس_ينيتياليز_فروم_بلوجين_كلاسنام` | `detect_secrets.core.plugins.initialize.from_plugin_classname` | دالة |
| `ديتكت_سيكرتس_كور_بلوجينس_ينيتياليز_فروم_سيكريت_نوع` | `detect_secrets.core.plugins.initialize.from_secret_type` | دالة |
| `ديتكت_سيكرتس_كور_بلوجينس_ينيتياليز_فروم_ملف` | `detect_secrets.core.plugins.initialize.from_file` | دالة |
| `ديتكت_سيكرتس_كور_بوتينتيال_سيكريت_بوتينتيال_سيكريت` | `detect_secrets.core.potential_secret.PotentialSecret` | دالة |
| `ديتكت_سيكرتس_كور_بوتينتيال_سيكريت_بوتينتيال_سيكريت_جسون` | `detect_secrets.core.potential_secret.PotentialSecret.json` | دالة |
| `ديتكت_سيكرتس_كور_بوتينتيال_سيكريت_بوتينتيال_سيكريت_حمّل_سيكريت_فروم_قاموس` | `detect_secrets.core.potential_secret.PotentialSecret.load_secret_from_dict` | دالة |
| `ديتكت_سيكرتس_كور_بوتينتيال_سيكريت_بوتينتيال_سيكريت_ضبط_سيكريت` | `detect_secrets.core.potential_secret.PotentialSecret.set_secret` | دالة |
| `ديتكت_سيكرتس_كور_بوتينتيال_سيكريت_بوتينتيال_سيكريت_هاش_سيكريت` | `detect_secrets.core.potential_secret.PotentialSecret.hash_secret` | دالة |
| `ديتكت_سيكرتس_كور_سجل_جلب_لوجير` | `detect_secrets.core.log.get_logger` | دالة |
| `ديتكت_سيكرتس_كور_سجل_كوستوم_لوجير` | `detect_secrets.core.log.CustomLogger` | دالة |
| `ديتكت_سيكرتس_كور_سجل_كوستوم_لوجير_ضبط_ديبوج_ليفيل` | `detect_secrets.core.log.CustomLogger.set_debug_level` | دالة |
| `ديتكت_سيكرتس_كور_سكان_جلب_فيلتيرس_ويث_باراميتير` | `detect_secrets.core.scan.get_filters_with_parameter` | دالة |
| `ديتكت_سيكرتس_كور_سكان_جلب_فيليس_إلى_سكان` | `detect_secrets.core.scan.get_files_to_scan` | دالة |
| `ديتكت_سيكرتس_كور_سكان_سكان_ديف` | `detect_secrets.core.scan.scan_diff` | دالة |
| `ديتكت_سيكرتس_كور_سكان_سكان_سطر` | `detect_secrets.core.scan.scan_line` | دالة |
| `ديتكت_سيكرتس_كور_سكان_سكان_فور_الوليستيد_سيكريتس_ين_ديف` | `detect_secrets.core.scan.scan_for_allowlisted_secrets_in_diff` | دالة |
| `ديتكت_سيكرتس_كور_سكان_سكان_فور_الوليستيد_سيكريتس_ين_ملف` | `detect_secrets.core.scan.scan_for_allowlisted_secrets_in_file` | دالة |
| `ديتكت_سيكرتس_كور_سكان_سكان_ملف` | `detect_secrets.core.scan.scan_file` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_باتشيد_ملف` | `detect_secrets.core.secrets_collection.PatchedFile` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون` | `detect_secrets.core.secrets_collection.SecretsCollection` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_بالضبط_يكوالس` | `detect_secrets.core.secrets_collection.SecretsCollection.exactly_equals` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_تريم` | `detect_secrets.core.secrets_collection.SecretsCollection.trim` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_جسون` | `detect_secrets.core.secrets_collection.SecretsCollection.json` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_حمّل_فروم_باسيلين` | `detect_secrets.core.secrets_collection.SecretsCollection.load_from_baseline` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_سكان_ديف` | `detect_secrets.core.secrets_collection.SecretsCollection.scan_diff` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_سكان_فيليس` | `detect_secrets.core.secrets_collection.SecretsCollection.scan_files` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_سكان_ملف` | `detect_secrets.core.secrets_collection.SecretsCollection.scan_file` | دالة |
| `ديتكت_سيكرتس_كور_سيكريتس_كوليكتيون_سيكريتس_كوليكتيون_ميرج` | `detect_secrets.core.secrets_collection.SecretsCollection.merge` | دالة |
| `ديتكت_سيكرتس_كور_وبجراديس_ف_0_12_وبجراد` | `detect_secrets.core.upgrades.v0_12.upgrade` | دالة |
| `ديتكت_سيكرتس_كور_وبجراديس_ف_1_0_وبجراد` | `detect_secrets.core.upgrades.v1_0.upgrade` | دالة |
| `ديتكت_سيكرتس_كور_وبجراديس_ف_1_1_وبجراد` | `detect_secrets.core.upgrades.v1_1.upgrade` | دالة |
| `ديتكت_سيكرتس_كور_وساج_اوديت_أضف_اوديت_اكتيون` | `detect_secrets.core.usage.audit.add_audit_action` | دالة |
| `ديتكت_سيكرتس_كور_وساج_اوديت_بارس_ارجس` | `detect_secrets.core.usage.audit.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير` | `detect_secrets.core.usage.ParserBuilder` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_افتراضي_خيارات` | `detect_secrets.core.usage.ParserBuilder.add_default_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_باسيلين_خيارات` | `detect_secrets.core.usage.ParserBuilder.add_baseline_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_بر_كوميت_ارجومينتس` | `detect_secrets.core.usage.ParserBuilder.add_pre_commit_arguments` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_بلوجين_خيارات` | `detect_secrets.core.usage.ParserBuilder.add_plugin_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_صفّي_خيارات` | `detect_secrets.core.usage.ParserBuilder.add_filter_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_أضف_كونسول_وس_ارجومينتس` | `detect_secrets.core.usage.ParserBuilder.add_console_use_arguments` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بارسير_بويلدير_بارس_ارجس` | `detect_secrets.core.usage.ParserBuilder.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_باسيلين_أضف_باسيلين_خيار` | `detect_secrets.core.usage.baseline.add_baseline_option` | دالة |
| `ديتكت_سيكرتس_كور_وساج_باسيلين_بارس_ارجس` | `detect_secrets.core.usage.baseline.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بلوجينس_أضف_بلوجين_خيارات` | `detect_secrets.core.usage.plugins.add_plugin_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_بلوجينس_بارس_ارجس` | `detect_secrets.core.usage.plugins.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_سكان_أضف_سكان_اكتيون` | `detect_secrets.core.usage.scan.add_scan_action` | دالة |
| `ديتكت_سيكرتس_كور_وساج_سكان_بارس_ارجس` | `detect_secrets.core.usage.scan.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_فيلتيرس_أضف_صفّي_خيارات` | `detect_secrets.core.usage.filters.add_filter_options` | دالة |
| `ديتكت_سيكرتس_كور_وساج_فيلتيرس_بارس_ارجس` | `detect_secrets.core.usage.filters.parse_args` | دالة |
| `ديتكت_سيكرتس_كور_وساج_كومون_فاليد_مسار` | `detect_secrets.core.usage.common.valid_path` | دالة |
| `ديتكت_سيكرتس_كور_وساج_كومون_ينيتياليز_بلوجين_سيتينجس` | `detect_secrets.core.usage.common.initialize_plugin_settings` | دالة |
| `ديتكت_سيكرتس_كونستانتس_فيريفيد_نتيجة` | `detect_secrets.constants.VerifiedResult` | دالة |
| `ديتكت_سيكرتس_كونستانتس_فيريفيد_نتيجة_فروم_سيكريت` | `detect_secrets.constants.VerifiedResult.from_secret` | دالة |
| `ديتكت_سيكرتس_مين_بارس_ارجس` | `detect_secrets.main.parse_args` | دالة |
| `ديتكت_سيكرتس_مين_سكان_ادهوك_نص` | `detect_secrets.main.scan_adhoc_string` | دالة |
| `ديتكت_سيكرتس_مين_مين` | `detect_secrets.main.main` | دالة |
| `ديتكت_سيكرتس_مين_هاندل_اوديت_اكتيون` | `detect_secrets.main.handle_audit_action` | دالة |
| `ديتكت_سيكرتس_مين_هاندل_سكان_اكتيون` | `detect_secrets.main.handle_scan_action` | دالة |
| `ديتكت_سيكرتس_وتيل_جيت_جلب_تراكيد_فيليس` | `detect_secrets.util.git.get_tracked_files` | دالة |
| `ديتكت_سيكرتس_وتيل_جيت_جلب_تشانجيد_بوت_ونستاجيد_فيليس` | `detect_secrets.util.git.get_changed_but_unstaged_files` | دالة |
| `ديتكت_سيكرتس_وتيل_جيت_جلب_روت_ديريكتوري` | `detect_secrets.util.git.get_root_directory` | دالة |
| `ديتكت_سيكرتس_وتيل_سيمفير_فيرسيون` | `detect_secrets.util.semver.Version` | دالة |
| `ديتكت_سيكرتس_وتيل_فيليتيب_ديتيرمين_ملف_نوع` | `detect_secrets.util.filetype.determine_file_type` | دالة |
| `ديتكت_سيكرتس_وتيل_فيليتيب_ملف_نوع` | `detect_secrets.util.filetype.FileType` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_جلب_كود_سنيبيت` | `detect_secrets.util.code_snippet.get_code_snippet` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_كود_سنيبيت` | `detect_secrets.util.code_snippet.CodeSnippet` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_كود_سنيبيت_أضف_سطر_أرقام` | `detect_secrets.util.code_snippet.CodeSnippet.add_line_numbers` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_كود_سنيبيت_ابلي_هيغليغت` | `detect_secrets.util.code_snippet.CodeSnippet.apply_highlight` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_كود_سنيبيت_جلب_سطر_رقم` | `detect_secrets.util.code_snippet.CodeSnippet.get_line_number` | دالة |
| `ديتكت_سيكرتس_وتيل_كود_سنيبيت_كود_سنيبيت_هيغليغت_سطر` | `detect_secrets.util.code_snippet.CodeSnippet.highlight_line` | دالة |
| `ديتكت_سيكرتس_وتيل_كولور_انسي_كولور` | `detect_secrets.util.color.AnsiColor` | دالة |
| `ديتكت_سيكرتس_وتيل_كولور_سوبورتس_انسي_كولورس` | `detect_secrets.util.color.supports_ansi_colors` | دالة |
| `ديتكت_سيكرتس_وتيل_كولور_كولوريز` | `detect_secrets.util.color.colorize` | دالة |
| `ديتكت_سيكرتس_وتيل_مسار_جلب_ريلاتيف_مسار` | `detect_secrets.util.path.get_relative_path` | دالة |
| `ديتكت_سيكرتس_وتيل_مسار_جلب_ريلاتيف_مسار_يف_ين_كود` | `detect_secrets.util.path.get_relative_path_if_in_cwd` | دالة |
| `ديتكت_سيكرتس_وتيل_مسار_كونفيرت_لوكال_وس_مسار` | `detect_secrets.util.path.convert_local_os_path` | دالة |
| `ديتكت_سيكرتس_وتيل_يمبورتليب_جلب_مودوليس_فروم_باكاج` | `detect_secrets.util.importlib.get_modules_from_package` | دالة |
| `ديتكت_سيكرتس_وتيل_يمبورتليب_يمبورت_أنواع_فروم_باكاج` | `detect_secrets.util.importlib.import_types_from_package` | دالة |
| `ديتكت_سيكرتس_وتيل_يمبورتليب_يمبورت_أنواع_فروم_مودول` | `detect_secrets.util.importlib.import_types_from_module` | دالة |
| `ديتكت_سيكرتس_وتيل_يمبورتليب_يمبورت_ملف_اس_مودول` | `detect_secrets.util.importlib.import_file_as_module` | دالة |
| `ديتكت_سيكرتس_وتيل_يمبورتليب_يمبورت_مودوليس_فروم_باكاج` | `detect_secrets.util.importlib.import_modules_from_package` | دالة |
| `ديتكت_سيكرتس_وتيل_ينجيكت_استدعاء_فونكتيون_ويث_ارجومينتس` | `detect_secrets.util.inject.call_function_with_arguments` | دالة |
| `ديتكت_سيكرتس_وتيل_ينجيكت_جلب_ينجيكتابل_فاريابليس` | `detect_secrets.util.inject.get_injectable_variables` | دالة |
| `ديتكت_سيكرتس_وتيل_ينجيكت_ماك_فونكتيون_سيلف_اوار` | `detect_secrets.util.inject.make_function_self_aware` | دالة |
| `ديتكت_سيكرتس_يكسيبتيونس_سيكريت_نوت_فاوند_عند_سبيسيفيد_سطر_خطأ` | `detect_secrets.exceptions.SecretNotFoundOnSpecifiedLineError` | دالة |
| `ديتكت_سيكرتس_يكسيبتيونس_نو_سطر_رقم_خطأ` | `detect_secrets.exceptions.NoLineNumberError` | دالة |
| `ديتكت_سيكرتس_يكسيبتيونس_ونابل_إلى_اقرأ_باسيلين_خطأ` | `detect_secrets.exceptions.UnableToReadBaselineError` | دالة |
| `ديتكت_سيكرتس_يكسيبتيونس_ينفاليد_باسيلين_خطأ` | `detect_secrets.exceptions.InvalidBaselineError` | دالة |
| `ديتكت_سيكرتس_يكسيبتيونس_ينفاليد_ملف` | `detect_secrets.exceptions.InvalidFile` | دالة |
| `ديتكت_سيكرتس_بر_كوميت_هوك_فيرسيون` | `detect_secrets.pre_commit_hook.VERSION` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_باسيك_اوث_SUB_ديليميتير_تشاراكتيرس` | `detect_secrets.plugins.basic_auth.SUB_DELIMITER_CHARACTERS` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_باسيك_اوث_ريسيرفيد_تشاراكتيرس` | `detect_secrets.plugins.basic_auth.RESERVED_CHARACTERS` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_AFFIX_REGEX` | `detect_secrets.plugins.keyword.AFFIX_REGEX` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_QUOTE` | `detect_secrets.plugins.keyword.QUOTE` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_دينيليست_REGEX` | `detect_secrets.plugins.keyword.DENYLIST_REGEX` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_دينيليست_REGEX_WITH_بريفيكس` | `detect_secrets.plugins.keyword.DENYLIST_REGEX_WITH_PREFIX` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_سكوار_براكيتس` | `detect_secrets.plugins.keyword.SQUARE_BRACKETS` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_سيكريت` | `detect_secrets.plugins.keyword.SECRET` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_كلوسينج` | `detect_secrets.plugins.keyword.CLOSING` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_وبتيونال_NON_وهيتيسباك` | `detect_secrets.plugins.keyword.OPTIONAL_NON_WHITESPACE` | ثابت |
| `ديتكت_سيكرتس_بلوجينس_كيورد_وبتيونال_وهيتيسباك` | `detect_secrets.plugins.keyword.OPTIONAL_WHITESPACE` | ثابت |
| `ديتكت_سيكرتس_كور_باسيلين_فيرسيون` | `detect_secrets.core.baseline.VERSION` | ثابت |
| `ديتكت_سيكرتس_كور_وساج_فيرسيون` | `detect_secrets.core.usage.VERSION` | ثابت |
