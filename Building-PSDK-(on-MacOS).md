> [!IMPORTANT]  
> In this page we assume that **you do have a brain** and that **you are able to guess more** than the explained steps.   
> Building an app is never as trivial as clicking a button, especially when people who made the App do not posses the system that you're trying to build the app on!

## Requirements

1. You have a Macintosh
2. You did clone [Pokémon Studio](https://github.com/PokemonWorkshop/PokemonStudio) and followed the Readme (excluding `Get the PSDK binaries`)
3. You have [Homebrew](https://brew.sh)
4. You have a [FMOD account](https://www.fmod.com)
5. You know the difference between ARM (RISC) and Intel Core (CISC)
6. You have any clue about how [Ruby does load extensions](https://ruby-hacking-guide.github.io/load.html)
7. You have any clue [how to build a ruby extension](https://github.com/rake-compiler/rake-compiler)

## Explanation

In order to make things easier for people, we do make a portable version of Ruby with PSDK's dependencies (LiteRGSS2, FMOD, etc...).

Fortunately, ruby is portable in some sense. As long as you are able to pull the right binaries for the target system, you can just share them and explain the OS where to find the dependencies.

In MacOS we do provide a `ruby-dist` directory that contains the following:

- Ruby's lib directory
- Ruby's bin directory
- `setup.sh` file

The `setup.sh` must be executable and will be used as source to specify which Ruby to use.

The `lib` directory will contain all the extra binaries in itself (those will be listed later).

The `ruby-dist` directory is supposed to be located in `psdk-binaries`

## Steps to make `ruby-dist`

1. Install Ruby 3.2: `brew install ruby`
2. Install SFML 2.6: `brew install sfml`
3. Make sure your computer is using Ruby 3.3 from Homebrew (and not Ruby 2.6).
4. Install `rake-compiler`: `gem install rake-compiler`
5. Steal Ruby's bin & lib directory. (Use cp, it's supposed to be located in `/opt/homebrew/Cellar/ruby/3.2.2_1`)
6. [Build LiteRGSS2](https://gitlab.com/pokemonsdk/litergss2) (It should be as simple as `git clone`, `git submodule update --init --recursive` and `rake compile`)
7. Copy `lib/LiteRGSS.bundle` into `ruby-dist/lib`
8. Install FMOD (copy the includes into `/opt/homebrew/include` and appropriate libs into `/opt/homebrew/lib`)
9. [Build Ruby-FMOD](https://github.com/NuriYuri/Ruby-Fmod) (It should be as simple as `git clone`, `rake-compile`)
10. Copy `lib/RubyFmod.bundle` into `ruby-dist/lib`
11. Copy all the extra required binaries for Ruby, FMOD and SFML into `ruby-dist/lib` (list of expected files in next chapter)
12. Create the `setup.sh` as in next code snippet
13. Create the `ruby-dist/lib/ruby/3.2.0/clean_load_path.rb` as in the code snippet following `setup.sh`

**setup.sh**

```bash
#!/bin/bash
HERE=$(pwd)
export PATH="$HERE/bin:$PATH"
export DYLD_LIBRARY_PATH="$HERE/lib:$DYLD_LIBRARY_PATH"
export LD_LIBRARY_PATH="$HERE/bin:$HERE/lib:$HERE/openssl/lib:$LD_LIBRARY_PATH"
export RUBYLIB="$HERE/lib/ruby/site_ruby/3.2.0:$HERE/lib/ruby/site_ruby/3.2.0/arm64-darwin23:$HERE/lib/ruby/site_ruby:$HERE/lib/ruby/vendor_ruby/3.2.0:$HERE/lib/ruby/vendor_ruby/3.2.0/arm64-darwin23:$HERE/lib/ruby/vendor_ruby:$HERE/lib/ruby/3.2.0:$HERE/lib/ruby/3.2.0/arm64-darwin23"
export RUBYOPT="--encoding utf-8:utf-8 -rclean_load_path"
```

> [!IMPORTANT]
> You have to replace `arm64-darwin23` with the appropriate architecture (you'll figure it out inside the `lib/ruby/3.2.0` directory).

> [!NOTE]  
> You might have to replace `3.2.0` with something else if you did not install Ruby 3.2.

**clean_load_path.rb**

```ruby
# This file assumes the user is ABSOLUTELY not using Ruby in a rbenv directory!
$LOAD_PATH.delete_if { |path| path.start_with?('/opt/homebrew') }
```

> [!CAUTION]
> If you did choose to follow the `rbenv` way or even worse `rvm` way, you'll have to exclude other things from `$LOAD_PATH`, probably your own home directory.

### Files expected in `ruby-dist/lib`

```bash
you@Your-Mac lib % ls -la *.dylib 
-rwx------  1 you  staff  4199552 Jan  2 12:47 libcrypto.3.dylib
lrwx------  1 you  staff       17 Nov 23 14:20 libcrypto.dylib -> libcrypto.3.dylib
-rwx------  1 you  staff  2586816 Jan  3 17:39 libfmod.dylib
-rwx------  1 you  staff   641824 Jan  2 12:49 libfreetype.6.dylib
lrwx------  1 you  staff       19 Aug 25  2023 libfreetype.dylib -> libfreetype.6.dylib
-rwx------  1 you  staff    72096 Jan  2 12:49 libogg.0.8.5.dylib
lrwx------  1 you  staff       18 Jun  4  2021 libogg.0.dylib -> libogg.0.8.5.dylib
lrwx------  1 you  staff       14 Jun  4  2021 libogg.dylib -> libogg.0.dylib
lrwx------  1 you  staff       14 Jun 21  2023 libpng.dylib -> libpng16.dylib
-rwx------  1 you  staff   209584 Jan  2 12:49 libpng16.16.dylib
lrwx------  1 you  staff       17 Jun 21  2023 libpng16.dylib -> libpng16.16.dylib
-rwx------  1 you  staff  6123904 Jan  2 12:47 libruby.3.2.dylib
lrwx------  1 you  staff       17 Mar 30  2023 libruby.dylib -> libruby.3.2.dylib
-rwx------  1 you  staff   207040 Jan  2 12:49 libsfml-audio.2.6.1.dylib
lrwx------  1 you  staff       25 Oct 30 01:03 libsfml-audio.2.6.dylib -> libsfml-audio.2.6.1.dylib
lrwx------  1 you  staff       23 Oct 30 01:03 libsfml-audio.dylib -> libsfml-audio.2.6.dylib
-rwx------  1 you  staff   514224 Jan  2 12:49 libsfml-graphics.2.6.1.dylib
lrwx------  1 you  staff       28 Oct 30 01:03 libsfml-graphics.2.6.dylib -> libsfml-graphics.2.6.1.dylib
lrwx------  1 you  staff       26 Oct 30 01:03 libsfml-graphics.dylib -> libsfml-graphics.2.6.dylib
-rwx------  1 you  staff   146256 Jan  2 12:49 libsfml-network.2.6.1.dylib
lrwx------  1 you  staff       27 Oct 30 01:03 libsfml-network.2.6.dylib -> libsfml-network.2.6.1.dylib
lrwx------  1 you  staff       25 Oct 30 01:03 libsfml-network.dylib -> libsfml-network.2.6.dylib
-rwx------  1 you  staff    94560 Jan  2 12:49 libsfml-system.2.6.1.dylib
lrwx------  1 you  staff       26 Oct 30 01:03 libsfml-system.2.6.dylib -> libsfml-system.2.6.1.dylib
lrwx------  1 you  staff       24 Oct 30 01:03 libsfml-system.dylib -> libsfml-system.2.6.dylib
-rwx------  1 you  staff   285536 Jan  2 12:49 libsfml-window.2.6.1.dylib
lrwx------  1 you  staff       26 Oct 30 01:03 libsfml-window.2.6.dylib -> libsfml-window.2.6.1.dylib
lrwx------  1 you  staff       24 Oct 30 01:03 libsfml-window.dylib -> libsfml-window.2.6.dylib
-rwx------  1 you  staff   793216 Jan  2 12:47 libssl.3.dylib
lrwx------  1 you  staff       14 Nov 23 14:20 libssl.dylib -> libssl.3.dylib
-rwx------  1 you  staff   194096 Jan  2 12:49 libvorbis.0.dylib
lrwx------  1 you  staff       17 Jul  4  2020 libvorbis.dylib -> libvorbis.0.dylib
-rwx------  1 you  staff   727936 Jan  2 12:49 libvorbisenc.2.dylib
lrwx------  1 you  staff       20 Jul  4  2020 libvorbisenc.dylib -> libvorbisenc.2.dylib
-rwx------  1 you  staff    73728 Jan  2 12:49 libvorbisfile.3.dylib
lrwx------  1 you  staff       21 Jul  4  2020 libvorbisfile.dylib -> libvorbisfile.3.dylib
-rwx------  1 you  staff   146144 Jan  2 12:47 libyaml-0.2.dylib
lrwx------  1 you  staff       17 Jun  1  2020 libyaml.dylib -> libyaml-0.2.dylib

you@Your-Mac lib % ls -la *.bundle
-rwx------  1 you  staff  1109616 Jan  3 17:46 LiteRGSS.bundle
-rwx------  1 you  staff   112512 Jan  3 17:24 RubyFmod.bundle
```

## Final note

If you successfully built everything. Studio should be able to start the game. If so, you can 7z the `ruby-dist` directory and share it (`ruby-dist` should be visible as a directory inside the 7z file!)