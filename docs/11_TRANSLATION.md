## Bengali-to-English Recipe Translation
1. For translating bengali recipes set GPT_KEY and HF_TOKEN in a .env file. Check .env.translation_example
2. Cross-check the bengali recipe file paths in the recipe-translations.ipynb. All extracted bengali recipes which are used in this experiment are inside "bengalirecipe/" folder.
3. Run recipe-translations.ipynb cell by cell.

### Models used in recipe translation
1. IndicTrans2 200M
2. TranslateGemma 4B
3. mBART-50
4. GPT-5 mini
