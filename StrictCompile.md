# Strict Compile

If you use the new compiler options to do a strict compile, you will find that DataDigger does not compile. This is due to a bug in Progress where the UIB generates code that is not compliant with this new option. 

The bug is at least present in 11.7

Also check my [blog entry](https://datadigger.wordpress.com/2017/11/01/too-strict-compile-option/) on this issue.