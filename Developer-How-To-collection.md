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

### manual install of phenix source version (select python version)
- install miniconda (to have the conda binary itself)
- download and extract phenix where you want
- Make a new directory and copy the following files/dirs into the new directory from the source installer:
  - file: `modules/cctbx_project/libtbx/auto_build/bootstrap.py`
  - dirs: `rest`, `modules`
- enter the new directory
- `rm -r modules/boost` to use boost from conda
- `python bootstrap.py base --builder=phenix --python=310`
- `python bootstrap.py build --builder=phenix --nproc=4` 
- adjust nproc and python version as needed
