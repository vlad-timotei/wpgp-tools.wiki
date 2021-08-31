Please test the following, both using the extension and the UserScript

- [x] C: Consistency tools on or off
- [x] C: QuickLinks - copy & open, remember option
- [x] C: Search in projects - all projects, plugin slug, scroll to section, remember options
- [x] C: Consistency suggestions singular and plural - loading, insert into editor, remember state
- [x] C: GT button - open, remember state
- [x] C: Anonymous author filter checkbox
- [x] C: Localized dates
- [x] C: Non-translatable items
- [x] C: GTE/PTE Bulk Consistency replacement - Choose, Ignore, Replace, Reject

<br>

- [x] GC: additional/missing end or start space ([missing end space](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11579622&filters%5Btranslation_id%5D=86600441), [additional end space](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86324790), [additional start space](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86714089), [missing start space](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11324038&filters%5Btranslation_id%5D=86562924))
- [x] GC: additional/missing end period symbol ([missing end period symbol](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11324044&filters%5Btranslation_id%5D=86562853), [additional end period symbol](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11324086&filters%5Btranslation_id%5D=86562316))
- [x] GC: additional/missing end colon ([missing end colon](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11324324&filters%5Btranslation_id%5D=86714093), [additional end colon](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11323920&filters%5Btranslation_id%5D=86714096))
- [x] GC: missing end ? or ! ([missing end ?](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11323967&filters%5Btranslation_id%5D=86714101), [missing end !](https://translate.wordpress.org/projects/wp-plugins/ultimate-social-media-icons/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=11324351&filters%5Btranslation_id%5D=86714106))
- [x] GC: prevent saving words
- [x] GC: count and match words
- [x] GC: warning labels

<br>


- [x] LC: custom period symbol (set custom symbol to `。` and check [ja project](https://translate.wordpress.org/projects/wp/dev/ja/default/))
- [x] LC: wrong diacritics ([string to test](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86341706))
- [x] LC: wrong quotes ([string to test](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86341706))
- [x] LC: wrong & ([string to test](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86341706))
- [x] LC: wrong / ([string to test](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86341706))
- [x] LC: wrong — ([string to test](https://translate.wordpress.org/projects/wp-plugins/updraftplus/stable/ro/default/?filters%5Bstatus%5D=either&filters%5Boriginal_id%5D=635658&filters%5Btranslation_id%5D=86341706))

<br>


- [x] HT: History compare:

| String status | Compared with |
| --- | --- |
| Old | Current |
| Rejected | Current |
| Waiting | Current |
| Fuzzy | Waiting |

- [x] HT: History count: old, untranslated, fuzzy, rejected, waiting, empty history, huge history
- [x] HT: History Tools in History page

<br>

- [x] Save before leaving prompt
- [x] Backup settings
- [x] GD Compatibility
- [x] Custom keyboard shortcuts

<br>


| Action | Shortcut | Alternative Shortcut |
| --- | --- | --- |
| **F**uzzy | Ctrl + \* (numeric keyboard) | Ctrl + Shift + **F**  | 
| **C**onsistency | Alt + **C** | 
| Copy consistency #**3** | Alt + **3** | *works for 1-3* |
| **G**oogle Translate | Alt + **G** | 
| Focus on **S**earch in **P**rojects  |   Alt + **S**  |  Alt + **P** |
| Insert all **N**on-translatables | Alt + **N** |
<br>



Things to check they work before a release:

- [x] UserScript is updated.
- [x] WPGPT_VERSION is updated.
- [x] API version is updated.
- [x] Test update workflow

- [x] Update Readme
- [x] Update Changelog
- [x] Update Video Demos

Ready to release a new version!