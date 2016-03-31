## Building SciLexer

1. Open scintilla/vcbuild.
2. Open SciLexer.sln in Visual Studio.
3. When prompted to upgrade VC++ compiler and libraries select "OK".
4. SciLexer (project) -> Properties -> VC++ -> Code Generation -> Enable Function-Level Linking: Yes
5. Build the project. It should be in Debug by default.
6. Build the project in Release.
The reason we generate 2 libraries is because ReClass 2015 uses the debug library in the debug profile and the release library in the release profile.
7. Close the solution.

## Building ReClass 2015

1. Open up ReClass.sln in the root repository folder.
2. When prompted to upgrade VC++ compiler and libraries select "OK".
3. Build the project. x64 or x86, Debug or Release.

You should now be able to find ReClass.exe or ReClass_Dbg.exe under the BIN folder.
