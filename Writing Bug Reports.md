My osx system is 10.9.4

I have everything installed referred from https://github.com/textmate/textmate

and I got this:
bash-3.2# ./configure && ninja
[13/555] Compile ‘Frameworks/OakAppKit/src/OakAppKit.mm’…
FAILED: '/usr/bin/clang++' -DOakAppKit_EXPORTS -include /Users/Leonardo/build/TextMate/Shared/PCH/prelude.mm -c -pipe -fPIC -gdwarf-2 -m64 -mmacosx-version-min=10.7 -isysroot "/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk" -funsigned-char -D'NULL_STR="\uFFFF"' -DREST_API='"https://api.textmate.org"' -Wall -Wwrite-strings -Wformat -Winit-self -Wmissing-include-dirs -Wno-parentheses -Wno-sign-compare -Wno-switch -Wno-address-of-temporary -IShared/include -fcolor-diagnostics -DNDEBUG -Os -fvisibility=hidden -std=c++1y -stdlib=libc++ -fobjc-abi-version=3 -fobjc-arc -fobjc-call-cxx-cdtors  -o /Users/Leonardo/build/TextMate/Frameworks/OakAppKit/src/OakAppKit.o -MMD -MF /Users/Leonardo/build/TextMate/Frameworks/OakAppKit/src/OakAppKit.o.d -I/Users/Leonardo/build/TextMate/include Frameworks/OakAppKit/src/OakAppKit.mm
Frameworks/OakAppKit/src/OakAppKit.mm:50:29: error: call to 'to_s' is ambiguous
        crash_reporter_info_t info(to_s([NSString stringWithFormat:@"sheet %@, window %@: title ‘%@’, is visible %s, is sheet %s, has sheet %s, delegate %@", sheet, window, window.title, BSTR(window.isVisible), BSTR(window.isSheet), BSTR(window.attachedSheet), window.delegate]));
                                   ^~~~
/Users/Leonardo/build/TextMate/include/ns/ns.h:8:20: note: candidate function
PUBLIC std::string to_s (NSString* aString);
                   ^
/Users/Leonardo/build/TextMate/include/ns/ns.h:9:20: note: candidate function
PUBLIC std::string to_s (NSData* aString);
                   ^
/Users/Leonardo/build/TextMate/include/ns/ns.h:10:20: note: candidate function
PUBLIC std::string to_s (NSError* anError);
                   ^
/Users/Leonardo/build/TextMate/include/ns/ns.h:11:20: note: candidate function
PUBLIC std::string to_s (NSEvent* anEvent, bool preserveNumPadFlag = false);
                   ^
1 error generated.
[13/555] Compile ‘Frameworks/updater/src/updater.cc’…
ninja: build stopped: subcommand failed.