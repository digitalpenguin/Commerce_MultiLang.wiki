*Both core `friendly_urls` and `use_alias_path` system settings need to be turned on!*

There is at the time of writing, only one system setting for CommerceMultiLang, and that is: 

`commercemultilang.default_lang`

This needs to be set to the language code that is the same as the `cultureKey` context setting on the context with your primary language.

For example, say you want to use three languages (English, German,French), you would have three contexts set up each with it's own `cultureKey` context setting set to the language code (en,de,fr). 

The `commercemultilang.default_lang` system setting should be set to the language your editor is most comfortable with out of those three. If it's English, set it to `en`.

The default language is what will be displayed in product grids and main windows in the MODX manager. The other languages will only be viewable/editable via the language tabs. on each window. This has no bearing on what your customers will see, it only affects the manager but it won't work without it.