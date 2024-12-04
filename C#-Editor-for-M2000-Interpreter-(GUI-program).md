This is an example of a c sharp editor. We can compile and execute programs. We can change dark and light mode for editor.

![cs editor gui](https://github.com/M2000Interpreter/Environment/blob/main/csGUI.png?raw=true)

<pre><code>
Clear // Clear all variables/objects
Flush // Empty the stack
first$={using System;
            using System.Drawing;
            using System.Windows.Forms;
             
            class CSharpPendulum
            {
                Form _form;
                Timer _timer;
             
                double _angle = Math.PI / 2, 
                       _angleAccel, 
                       _angleVelocity = 0, 
                       _dt = 0.1;
             
                int _length = 50;
             
                [STAThread]
                static void Main()
                {
                    var p = new CSharpPendulum();
                }
             
                public CSharpPendulum()
                {
                    _form = new Form() { Text = "Pendulum -  Γιώργος", Width = 400, Height = 200 };
                    _timer = new Timer() { Interval = 30 };
             
                    _timer.Tick += delegate(object sender, EventArgs e)
                    {
                        int anchorX = (_form.Width / 2) - 12,
                            anchorY = _form.Height / 4,
                            ballX = anchorX + (int)(Math.Sin(_angle) * _length),
                            ballY = anchorY + (int)(Math.Cos(_angle) * _length);
             
                        _angleAccel = -9.81 / _length * Math.Sin(_angle);
                        _angleVelocity += _angleAccel * _dt;
                        _angle += _angleVelocity * _dt;
             
                        Bitmap dblBuffer = new Bitmap(_form.Width, _form.Height);
                        Graphics g = Graphics.FromImage(dblBuffer);
                        Graphics f = Graphics.FromHwnd(_form.Handle);
             
                        g.DrawLine(Pens.Black, new Point(anchorX, anchorY), new Point(ballX, ballY));
                        g.FillEllipse(Brushes.Black, anchorX - 3, anchorY - 4, 7, 7);
                        g.FillEllipse(Brushes.DarkGoldenrod, ballX - 7, ballY - 7, 14, 14);
             
                        f.Clear(Color.White);
                        f.DrawImage(dblBuffer, new Point(0, 0));    
                    };
             
                    _timer.Start();
                    Application.Run(_form);
                }     
            }
            }
title$="C# Editor"
typ$="cs"
W$=""
path$=""
Dir User
lookpath$=dir$
Declare NotePad Form
Declare Pad EditBox Form NotePad
Declare Inform1 Button Form NotePad
With Inform1, "Caption" as Informe$
Method Inform1, "Colors", 15, #FFA000
With Inform1, "Locked", True
Declare File1 Combobox Form NotePad
Declare Edit1 Combobox Form NotePad
Declare Run1 Combobox Form NotePad
Declare Help1 Combobox Form NotePad
With File1,"label","File", "listtext" As list$, "list" As list$(), "Hover", true
With Edit1,"label","Edit",  "Mark", Color(255,100,0), "Hover", True
With Run1,"label","Run",  "Mark", Color(255,100,0), "Hover", True
With Help1,"label","Help",  "Mark", Color(255,100,0), "Hover", True

With NotePad, "Title" As Caption$, "Visible" As Visible, "TitleHeight" As tHeight, "Sizable", True
With NotePad, "UseIcon", True, "UseReverse", True
With Pad, "Text" As Pad.text$, "ShowAlways", True,"NoColor", True,"SelLength" as SelLength
With Pad, "ColorSet", 1, "linespace", 30, "NoCenterLineEdit", True   ' we can tongle value of  NoCenterLineEdit  using shift F9
Method Pad, "UserColorSet", false, , -#ff0000
Def TitleStr$(a$)=Ucase$(Left$(a$,1))+Mid$(a$,2)
Filename$=Dir$+"pendulum.cs"

Caption$=TitleStr$(File.Name$(Filename$)) +" - C# Editor"
Title "",0
Method NotePad,"MakeStandardInfo", 1
Method NotePad,"move", 2000, 4000, 8000, 4000
Layer NotePad {Cls #FFA000}
With File1,"MenuStyle", True, "MenuWidth", 3000 
With Edit1,"MenuStyle", True, "MenuWidth", 3000,"menuEnabled" as Enabled() 
With Run1,"MenuStyle", True, "MenuWidth", 3000,"menuEnabled" as Comp.Enabled()
With Help1,"MenuStyle", True, "MenuWidth", 3000 
With File1, "MenuEnabled" As mEnable()
For This {
      mi$="MenuItem"  // is a temporary variable only for For This Block
      With File1, "MenuGroup","This"
      Method File1, mi$,"Open",True
      Method File1, mi$,"Save",True
      Method File1, mi$,""    //  only  a line here
      Method File1,"MenuRadio","txt files",True,False
      Method File1,"MenuRadio","cs files",True,True
      
      Method File1, mi$,""
      Method File1, mi$,"Close",True
      Method File1, mi$,""
      Method File1, mi$,"Quit",True
           
      
      With Edit1, "MenuGroup","This"
      Method Edit1, mi$,"Cut",False
      Method Edit1, mi$,"Copy",False
      Method Edit1, mi$,"Paste",True
      Method Edit1, mi$,""
      Method Edit1, mi$,"Less Indent",True
      Method Edit1, mi$,"More Indent",True  
      
      With Run1, "MenuGroup","This"
      Method Run1, mi$,"Compile test",true
      Method Run1, mi$,"Run test > out",False
      Method Run1, mi$,"Run test",False
      Method Run1, mi$,"Show Out.Txt",False
      Method Run1, mi$,""
      Method Run1, mi$,"Compile Final",true
      Method Run1, mi$,"Open Cmd.exe",true
    
      With Help1, "MenuGroup","This"
      Method Help1, mi$, "About", True
      Method Help1, mi$,""
      Method Help1, mi$,"Bright Theme",true
      Method Help1, mi$,"Dark Theme",true
}

if exist(Filename$) then
      Document BackUp$
      Load.Doc BackUp$, filename$
else
      Document BackUp$=first$
end if
Pad.text$=BackUp$
Function NotePad.Unload {
      Read New &Ok
      After 30 {Call local File1.DblClick(8) }
      Ok=True

}
Function Notepad.Resize {
      Layer NotePad { Cls Color(255, 160, 0) ,0}
      With NotePad, "Width" As NP.Width, "Height" As NP.Height, "TitleHeight" As tHeight
      tHeight1=theight*2
      Method File1,"move", twipsX*3, tHeight,  twipsX*80, tHeight
      Method Edit1,"move", twipsX*3+twipsX*80, tHeight,  twipsX*80, tHeight
      Method Run1,"move", twipsX*3+twipsX*160, tHeight,  twipsX*80, tHeight
      Method Help1,"move", twipsX*3+twipsX*240, tHeight,  twipsX*160, tHeight
      Method Inform1,"move", twipsX*3+twipsX*320, tHeight,  twipsX*240, tHeight
      If NP.height>1000 Then {
            Method Pad,"move", twipsX*3, tHeight1,  NP.Width-twipsX*6, NP.Height-tHeight1-twipsY*3
            With Pad, "NoWrap" As NoWrap
            If Not NoWrap Then Method Pad,"Resize"
      }
}
Function Edit1.OpenMenu {
            Local X
            X=SelLength>0
            Enabled(0)=X
            Enabled(1)=X
}

Function Edit1.DblClick {
      Read Local Edit1index
      Select Case Edit1index
      Case 0
            {
            Method Pad,"mn1sub"
            Method Pad,"Resize"
            }
      Case 1
            Method Pad,"mn2sub"
      Case 2
            {
                 Method Pad, "mn3sub"
                 Method Pad,"GetFocus"
                 Method Pad,"Resize"
           }
        Case 4
           {
                  Method Pad,"PressKey", 9, 1
            }
        Case 5
           {
                  Method Pad,"PressKey", 9, 0
            }
      End Select

}
Function Pad.Inform {
      Read New L, P
      Informe$=format$("{0}-{1}", L,P)
      Method Pad,"Show"
}
Function Pad.PopUp {
      Read Local X, Y
      Method Pad,"PopUpMenu", "",X , Y
}
function cs_choose{
       With Pad, "ColorCollection1", lcase$("|abstract|as|base|bool|break|byte|case|catch|char|checked|class|const|continue|decimal|default|delegate|do|double|else|enum|event|explicit|extern|false|finally|fixed|float|for|foreach|goto|if|implicit|in|int|interface|internal|is|lock|long|namespace|new|null|object|operator|out|override|params|private|protected|public|readonly|ref|return|sbyte|sealed|short|sizeof|stackalloc|static|string|struct|switch|this|throw|True|try|typeof|uint|ulong|unchecked|unsafe|ushort|using|using|static|virtual|void|volatile|while|add|alias|ascending|async|await|by|descending|dynamic|equals|from|get|global|group|into|join|let|nameof|on|orderby|partial|remove|select|set|value|var|when|where|yield|"),"NoColor", False, "UseCase", True,"ExtraFront", "_", "LineComment2", "", "CommentSymbols","[/][/]", "ComSymbolsWidth", 2, "CommentLineLight", false, "MultiLineComment1", "/*","MultiLineComment2", "*/"
      With Pad, "WordCharLeft",". ,+-=/*^()[];<>:?", "WordCharRight"," .,+-=/*^()[];<>?:","OtherSymbols","@","UseColon",";"
      With Pad,"StartSymbols", "+-&|*=></,.1234567890()'"+chr$(34), "StringSep2","'", "EnablePairs", True, "linespace", 30
      With Pad, "SearchWords", True, "nowrap", True, "AllowInsertBrackets",  True, "SpaceIndent", 2, "HighlightParagraph", True, "Default", True
      Method Pad, "ReColor"
      Method Pad, "Show"
}

Function Dark(){  '  13619071
      With Pad, "ColorSet", 0, "linespace", 60, "SelectionColor", -#FF0000, "SelectionTextColor", -color(14), "HighLightColor", -Color(60,60,128)
       Method Pad, "Colors", -color(50,50,50),-color(14),,,-color(0)
        Method Pad, "SetBarStyle", #DD9033, -1
      Method Pad, "Show"
      
      
}
Function Bright(){
      With Pad, "ColorSet", 1, "HighLightColor", -Color(225,255,255)
      Method  Pad, "UserColorSet",0,,,,,,,,-#FF0000
      With Pad, "ColorSet", -1
      Method Pad, "SetBarStyle", color(50, 100,  200), 5, 15
      Method Pad, "ColorsReset"
      Method Pad, "ResetSelColors"
      Method Pad, "Show"
}

Function Run1Status() {
      if file.type$(filename$)="cs" then
            Comp.Enabled(0)=True
            Comp.Enabled(1)=False
            Comp.Enabled(2)=False
            Comp.Enabled(5)=True        
      else
            Comp.Enabled(0)=False
            Comp.Enabled(1)=False
            Comp.Enabled(2)=False
            Comp.Enabled(5)=False            
      end if
}
Function File1.MenuChecked {
Read New RadioIndex // 3 or 4
If RadioIndex =3 Then {
      After 30 { Static a$="."+File.type$(Filename$), b$=File.name$(Filename$)
      Filename$=File.path$(Filename$)+Left$(b$,Len(b$)-Len(a$))+".txt"
      Caption$=TitleStr$(File.Name$(Filename$)) +" - M2000 Pad"
      typ$="txt"
      Call local Run1Status()
      With Pad, "ColorCollection1", "","NoColor", True,  "UseCase", False
      Pad.text$=Pad.text$
      Method Pad, "Show"
      }
} Else.If RadioIndex =4 Then {
     After 30 { local a$="."+File.type$(Filename$), b$=File.name$(Filename$)
      Filename$=File.path$(Filename$)+Left$(b$,Len(b$)-Len(a$))+".cs"
      Caption$=TitleStr$(File.Name$(Filename$)) +" - M2000 Pad"
      typ$="cs"
      Call local cs_choose()
      Call local Run1Status()
      }      
}

}
Function File1.DblClick {
// we use functions As subs here
// each function and each module have a name (define a namespace)
// but here real module name is the File1.DblClick() host module
// this is done because is a Gui Event Service Function
// and is Call With Local tag (Call Local)
      Read New File1index
      Local cont, cont2, f$, NL$={
      }
      File1index++
      // Because we want some jumps..we use  On Goto
      // on Goto need here a block
      {
      On File1index Goto Open1, Save1, ExitNow, ExitNow, ExitNow, ExitNow, Save2, ExitNow,  Unload
Exitnow:
      Exit
Open1:
      If Pad.text$<>BackUp$ Then {
            If Ask("Save Changes first?",title$, "Yes","No")=1 Then Goto Save1
      }
     Layer NotePad {
           Open.file filename$,,"Load Text ("+typ$+") File",typ$
     }
     
     Method Pad,"GetFocus"
     Read f$
     If f$<>"" Then {
           Filename$=f$
           If Exist(F$) Then {
           Clear BackUp$
           Call Local Run1Status()
           Load.Doc BackUp$, f$
           
           Caption$=TitleStr$(File.Name$(Filename$)) +" - C# Editor"
           lookpath$=file.path$(Filename$)
           // silent means here without refresh
           With Pad, "SelStartSilent", 0, "SellengthSilent",0 
           Pad.text$=BackUp$
           } Else Pad.text$="": Clear BackUp$
           Method Pad, "ReColor"
      }
      Exit
Save1:
      Layer NotePad {
            Save.As Filename$,,"Save Text ("+typ$+") File",typ$
      }
      If Not cont2 Then Method Pad,"GetFocus"
      Read f$   ' from save.as we get a value
      If f$="" Then Exit 
      If Lcase$(File.type$(f$))<>typ$ Then f$=f$+"."+typ$
      If Exist(f$) Then  If Ask(NL$+"Overwrite"+NL$+f$,title$, "Yes","No")<>1 Then Exit
      Try ok {
        Clear BackUp$
        BackUp$=Pad.text$
        Save.Doc BackUp$, f$  ' by default 2 - Utf-8
        filename$=f$
        lookpath$=file.path$(Filename$)
        Caption$=TitleStr$(File.Name$(Filename$)) +" - C# Editor"
      }
     If ok Else Beep
     If Not cont Then Exit
Save2:
      cont=True
      If Pad.text$<>BackUp$ Then {
            If Ask("Save Changes?",title$, "Yes","No")=1 Then Goto Save1
      }
      Clear BackUp$
      Pad.text$=""
      If Cont2 Then {
            Method NotePad, "CloseNow"
      } Else {
            FileName$=Dir$+"Untitled."+typ$
            Caption$=TitleStr$(File.Name$(Filename$)) +" - C# Editor"
            Method Pad, "Resize"
      }
      Exit
Unload:
      Cont2=True : Goto Save2
      }
}
function gecsc_folder {
             dir path$(0x24)+"Microsoft.NET\Framework\"
             dir ? dir$, "Choose Framework"
             path$=dir$
             dir user
}

thread {
      informe$=if$((tick mod 4 +1) ->"|", "/","-","\")
      If not Comp.Enabled(3) then {
            if exist(dir$+"test.bat") then {
                  Informe$="ready to compile"
                  Comp.Enabled(3)=True
                  Comp.Enabled(0)=True
                  Method Pad,"Show"                  
            }
      } else.if exist(lookpath$+"test.exe") then {
             Comp.Enabled(1)=true
             Comp.Enabled(2)=true
             informe$="Compiled"
             thread this hold
      }

} as lookEXE interval 1000
thread lookEXE hold
Function Run1.DblClick {
      Read New Run1index
      select case Run1index
      case 0
      {            
            Comp.Enabled(0)=False
            Comp.Enabled(1)=False
            Comp.Enabled(2)=False
            Comp.Enabled(3)=False
            Informe$=""
            Call local gecsc_folder()
            if  path$="" then Beep:Comp.Enabled(0)=True :exit
            if not exist(path$+"csc.exe") then beep : Comp.Enabled(0)=true : exit 
            try {
                   if exist(dir$+"test.bat") then dos "del "+quote$(dir$+"test.bat");
                  if exist(dir$+"test.exe") then dos "del "+quote$(dir$+"test.exe");
            }
            local aa$
            Document aa$=Pad.text$
            dir user
            Save.doc aa$, "test.cs", 2   ' for UTF-8  see help
            
            if instr(aa$,"System.Windows.Forms")>9 then w$="win" else w$=""
            clear aa$
            aa$={setlocal
                        set PATH=}+Path$+{;
                        set LIB=%WINDIR%\Microsoft.NET\Framework\;
                        csc.exe  /target:}+w$+{exe /out:test.exe test.cs
                        endlocal
                        }
            Save.doc aa$, "test.bat", 3  ' Ansi for bat
            after 300 {
                  dir user
                  dos "cd "+dir$+" && test.bat  > out.txt";
                  after  200 {
                  
                        Thread lookEXE interval 100
                        Thread lookEXE Restart
                  }                 
                  'Method Pad,"GetFocus"
            }
           after 500 {Comp.Enabled(0)=true}
      }
      case 1
            {
                  thread lookEXE Hold
                  After 40 {
                  if w$="" then
                         dos "cd "+dir$+" && test.exe > out.txt";
                        Comp.Enabled(3)=True
                   else
                         win dir$+"test.exe"
                   end if
                  }
            }
      case 2
            {
                  thread lookEXE Hold
                  After 40 {
                  if w$="" then
                         dos "cd "+dir$+" && test.exe"
                        Comp.Enabled(3)=False
                   else
                         win dir$+"test.exe"
                   end if
                  }
            }
      case 3
        {
            try {win "out.txt"
            Thread lookEXE hold
            }
            informe$=""
      }
      case 5
      {
            local aa$
            Document aa$
            try {
                  Call local gecsc_folder()
                  if  path$="" then exit
                  if not exist(Filename$) then 
                        Call local File1.DblClick(1)
                  else
                        Load.doc aa$, Filename$
                        if aa$<>Pad.text$ then Call local File1.DblClick(1)
                        if instr(aa$,"System.Windows.Forms")>9 then w$="win" else w$=""
                        clear aa$
                  end if
                  aa$={setlocal
                        set PATH=}+Path$+{;
                        set LIB=%WINDIR%\Microsoft.NET\Framework\;
                        csc.exe  /target:}+w$+{exe /out:}+quote$(File.Name.only$(Filename$)+".exe")+" "+quote$(File.Name$(Filename$))+{
                        endlocal
                  }
                  Save.doc aa$, "final.bat", 3
                  After 40 {
                        dos "cd "+shortdir$(dir$)+" && final.bat";
                  }     
            }
      }   
      case 6
      dos "cd "+quote$(dir$)+" && cls "   
      end select
}
Function Help1.DblClick {
     rem  Read New Help1index  // we get the number without variable
      select case Number
      case 0
      {
          Local A, info$
            Info$={
                  This is an example
                  of an editor for c#
                  written for M2000 Environment
                  use F1 to change wrap
                  }
            A=Ask(info$,title$,"","")
            Method Pad, "GetFocus"
      }
      Case 2
      Call Local Bright()
      Case 3
      Call Local Dark()
      End Select

}
Function Notepad.InfoClick {
    Read New X
    If X=0 Then Call Local Help1.DblClick(0)  ' 0 for first menu item
}
Call Local Notepad.Resize()
// open As modal
Title "", 0
Call local cs_choose()
Call Local Bright()
Method NotePad,"Show" , 1
Declare Pad Nothing
Declare NotePad Nothing 
If Module(Info) Then
    Title "Info"
    keyboard "INFOBasic", 13
end if

</code></pre>