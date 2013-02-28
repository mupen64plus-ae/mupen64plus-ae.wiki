* Before committing anything to the ./jni/ folder, carefully consider whether those changes belong in the upstream repositories.  If so, the changes should be pushed upstream using a pull request to [Richard](https://bitbucket.org/richard42).  If in doubt, just ask.
   - [core] (https://bitbucket.org/richard42/mupen64plus-core)
   - [front-end] (https://bitbucket.org/richard42/mupen64plus-ui-console)
   - [gles2rice] (https://bitbucket.org/richard42/mupen64plus-video-rice)
   - [gles2glide64] (https://bitbucket.org/richard42/mupen64plus-video-glide64mk2)
   - [audio-sdl] (https://bitbucket.org/richard42/mupen64plus-audio-sdl)
   - [rsp-hle] (https://bitbucket.org/richard42/mupen64plus-rsp-hle)
* Create branches for experimental work and major new features.
* When committing a bugfix, commit the entire bugfix and nothing but the bugfix.  This facilitates cherry-picking.