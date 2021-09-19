From revision 46, installation of M2000 need an installation of Access2007 runtime (maybe other Access runtimes can be used). This can be used for 32 and 64 bit operating systems.

The main reason for this change is to provide proper help reading (is a mdb file) in Linux with Wine and for 64 bits systems (so jet40 not needed any more). Proper version for wine is 1.8. Although it can be run in wine 3.0 and the installation process make no complain, the connection to databese through ADO is not possible. Perhaps something is wrong with wine 3.0. M2000 can run, but has no database support.

It is significant, in wine, to use native oleaut32, we get interpreter at ten times faster than with build in one. Also in M2000 console if open a form, say a messagebox, then after the form close maybe (not always) focus lost from application, and we need to clik to console to set the focus. This not happen in a Windows os (from Xp to 10).

**instalation in Wine:**

sudo apt-get install wine1.8 winetricks
wine wineboot
winetricks winecfg

in configure dialog: 
1. choose windows 7 or 8.1
2. from libraries choose to override the oleaut32 (native then build in)

In console:
winetricks vb6run art2kmin mdac28

(the art2kmin is Access2007 runtime)

From Menu Wine -> Explore C
Get this file: https://github.com/M2000Interpreter/Version9/blob/master/M2000language.exe
Place M20000language.exe and execute it

**Installation in Windows:**

1. We have to download runtime for Access 2007.
2. We can use https://github.com/M2000Interpreter/Version9/blob/master/m2000.cer as a certificate as Trustet Root Certification Authorities, Or we have to block Defender or something like this, because they are suspicious for virus, and they predict whatever they figure from the code.
3. So now we can install the code donloading the setup executable from this link:
https://github.com/M2000Interpreter/Version9/blob/master/M2000language.exe


_Installation checked in Windows Xp (32bit), Windows 7 (32bit), Windows 8 (64bit), Windows 10 (64bit), Ubuntu Studio 64 bit with Wine in prefix at 64 bit._
