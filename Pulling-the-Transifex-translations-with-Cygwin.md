1. Install cygwin and the following packages using the cygwin setup tool:
    * git
    * libsasl2
    * python-setuptools
2. Open a cygwin terminal and stay in the home directory
3. Install transifex client by typing
    * `easy_install --upgrade transifex-client`
4. Configure git by typing
    * `git config --global user.name "John Foo"`
    * `git config --global user.email foo@bar.com`
5. Configure transifex client by typing
    * `tx init`

To confirm proper setup, navigate to your mupen64plus-ae working directory and type
* `git status`
* `tx status`

To pull the latest translations, navigate to the tools directory in your mupen64plus-ae working directory and type
* `./pull-translations.sh`