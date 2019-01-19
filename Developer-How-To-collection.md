### update documentation
- edit files in `./rst_files` [ReStructured Text, see [help](http://docutils.sourceforge.net/docs/user/rst/quickstart.html)]

- run `phenix_html.rebuild_docs process_all_files=1 top_dir=modules/qrefine`

- ask Mark to update homepage

### release new version
- add release notes to `CHANGES.md` and commit changes

- increment using an annotated git tag:
e.g. `git tag -a v1.3 -m 'helpful message'`

- [optional] update version print out using `phenix.python ./utils/make_version.py` (also automatic during bootstrap install)

- tags require explicit push: `git push --tags`

- edit release page with release notes or remove automatic release from github if unwanted



