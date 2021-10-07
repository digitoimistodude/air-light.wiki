Air-light can be used with [Windows LEMP](https://github.com/digitoimistodude/windows-lemp-setup) and [Laragon](https://laragon.org/). If you want to build your own "native" and clean Windows LEMP server, you can read the comprehensive tutorial here: [Setting up a local server on Windows 10 for WordPress theme development](https://rolle.design/local-server-on-windows-10-for-wordpress-theme-development). If you prefer more straightforward approach, install [Laragon](https://laragon.org/). We do not recommend services like XAMPP or WAMP, they are cumbersome to use with Air-light.

## Using with dudestack and Laragon

1. Install [Laragon](https://laragon.org/)
2. Get [dudestack](https://github.com/digitoimistodude/dudestack/) to C:/laragon/www
3. Run bin/laragon.sh to create a WP project
4. Git clone air-light to C:/laragon/www
5. Run bin/newtheme-laragon.sh to create a new WP theme

## Laragon without dudestack

1. Follow the steps introduced [here](https://github.com/digitoimistodude/air-light/wiki/Using-with-Local-by-Flywheel-or-other-3rd-party-development-environment)

## Debuggers

Please note that [debuggers for gulp and for your editor](https://github.com/digitoimistodude/air-light#debuggers) like phpcs **do not** work out of the box on Windows. For vscode you will need [vscode-windows-helpers](https://github.com/ronilaukkarinen/vscode-windows-helpers).