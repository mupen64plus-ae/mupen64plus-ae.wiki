* Before committing anything to the ./jni/ folder, carefully consider whether those changes belong in the upstream repositories.  If so, the changes should be pushed upstream using a pull request to [Mupen64Plus](http://github.com/mupen64plus).  If in doubt, [please ask] (http://www.paulscode.com/forum/index.php?board=16.0).
   - [mupen64plus-audio-sdl] (http://github.com/mupen64plus/mupen64plus-audio-sdl)
   - [mupen64plus-core] (http://github.com/mupen64plus/mupen64plus-core)
   - [mupen64plus-rsp-hle] (http://github.com/mupen64plus/mupen64plus-rsp-hle)
   - [mupen64plus-ui-console] (http://github.com/mupen64plus/mupen64plus-ui-console)
   - [mupen64plus-video-glide64mk2] (http://github.com/mupen64plus/mupen64plus-video-glide64mk2)
   - [mupen64plus-video-rice] (http://github.com/mupen64plus/mupen64plus-video-rice)
* Branching
   - Create branches for experimental work and major new features.
   - This is especially important for changes that have upstream implications.
* Commits
   - Commits should represent one logical change to the application.  This is especially important with bugfixes. **Commit the entire bugfix and nothing but the bugfix**, so that it is easy to cherry-pick between branches.
   - Every commit should build.  If this isn't possible, the title should say "UNBUILDABLE" and the description message should explain why.  This makes it easier to use git-bisect and is just good etiquette.
* Commit messages
   - Format
       - one-line title, **72 characters max**
       - empty line
       - multi-line description (optional), preferably hard-wrapped at 72 characters
   - The title should be informative and use a prefix to simplify browsing.  Some prefix examples:
       - **front:** Changes to Android/Java front-end and/or structural changes to xml
       - **audio-sdl, core, rsp-hle, ui-console, glide, rice, etc:** Changes to a native library.
       - **res:** Changes to resources, e.g. string tweaks and icon changes
       - **assets:** Changes to assets folder
       - **cleanup:** Purely cosmetic changes to the source, logic not altered
       - **doc:** Changes to documentation folder
       - etc.
   

