## i18n architecture and prepare the environment

NgsPacker is multilingualized with [WPFLocalizeExtension](https://github.com/XAMLMarkupExtensions/WPFLocalizeExtension).
The language data is in Resource.resx, but please don't mess with it when supporting multiple languages. Please install [ResXManager](https://marketplace.visualstudio.com/items?itemName=TomEnglert.ResXManager) in your visual studio.

![image](https://user-images.githubusercontent.com/480173/219905307-caf534d4-3e08-4edd-bc84-c44de1a77f6a.png)

## Translation procedure

When you open ResXManager, the translation key and translation text are displayed as shown below.

![image](https://user-images.githubusercontent.com/480173/219905388-39749ebd-d8d2-46a8-b3f0-e08a16be7be4.png)

Text according to the language on the right is displayed according to this key. English is the default.

If you want to add a language, please click Add new language from the upper left menu.

![image](https://user-images.githubusercontent.com/480173/219905486-3b209d2d-0d1f-4746-9ad8-213180a0dfd0.png)

Then, the following modal will be displayed, so add the language you want to translate from the pull-down menu. In this example, `ru-RU` in Russia is selected ( ** NOT `ru`** ), but it is also possible to specify the region like `ru_UA` for the Russian language used in Ukraine.

![image](https://user-images.githubusercontent.com/480173/219905880-79b1b0c2-03b7-434a-9912-fe7d65203ecf.png)

Selecting Russian in the previous modal will add a Russian column. Please add the translation here.

![image](https://user-images.githubusercontent.com/480173/219905979-85fa6c1a-d2ac-4f0b-a87e-dea7c5a73c8c.png)

## Modification of main body source code

NgsPacker is assumed to be used in English and Japanese by default, and other languages are removed. To recognize the added language, you need to modify LocalizeService.cs and NgsPacker.csproj.

First, fill in the language added earlier in LocalizeService.cs.

```diff
    public LocalizeService(string locale = null)
    {
        locale ??= CultureInfo.CurrentCulture.ToString();

        Debug.WriteLine(CultureInfo.GetCultures(CultureTypes.AllCultures));

        SupportedLanguages = CultureInfo.GetCultures(CultureTypes.AllCultures).Where(
                c =>
                    c.IetfLanguageTag.Equals("en-US", StringComparison.Ordinal) ||
-                    c.IetfLanguageTag.Equals("ja-JP", StringComparison.Ordinal))
+                    c.IetfLanguageTag.Equals("ja-JP", StringComparison.Ordinal) ||
+                    c.IetfLanguageTag.Equals("ru-RU", StringComparison.Ordinal))
            .ToList();
        SetLocale(locale);
    }
```

Then remove the line for the language you are removing in NgsPacker.csproj.

![image](https://user-images.githubusercontent.com/480173/219905825-29a89d06-ef6d-4608-97b5-58ebd6d3b3b3.png)

If you build in this state, Russian will be added to the language setting item on the setting page, and please confirm that the translated text is reflected.

![image](https://user-images.githubusercontent.com/480173/219906307-81cff749-8f7f-4dcc-a1e5-e5801bb184d0.png)

Note that the language key may change in the future.