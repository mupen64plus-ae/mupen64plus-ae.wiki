* Before committing anything to the ./jni/ folder, carefully consider whether those changes belong in the upstream repositories.  If so, the changes should be pushed upstream using a pull request to [Richard](https://bitbucket.org/richard42).  If in doubt, [please ask] (http://www.paulscode.com/forum/index.php?board=16.0).
   - [core] (https://bitbucket.org/richard42/mupen64plus-core)
   - [front-end] (https://bitbucket.org/richard42/mupen64plus-ui-console)
   - [gles2rice] (https://bitbucket.org/richard42/mupen64plus-video-rice)
   - [gles2glide64] (https://bitbucket.org/richard42/mupen64plus-video-glide64mk2)
   - [audio-sdl] (https://bitbucket.org/richard42/mupen64plus-audio-sdl)
   - [rsp-hle] (https://bitbucket.org/richard42/mupen64plus-rsp-hle)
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
       - **core, audio-sdl, gles2rice, etc:** Changes to a native library.
       - **res:** Changes to resources, e.g. string tweaks and icon changes
       - **assets:** Changes to assets folder
       - **cleanup:** Purely cosmetic changes to the source, logic not altered
       - **doc:** Changes to documentation folder
       - etc.
   

