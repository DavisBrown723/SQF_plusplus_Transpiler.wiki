***

# Translating an SQF++ string to SQF

    ["systemchat(5);"] call sqfpp_fnc_compile;

# Translating an SQF++ file to SQF

    ["file.sqf++"] call sqfpp_fnc_compileFile;

Both methods take an optional second parameter - boolean. If true (default), the translated code will be compiled and returned as type CODE. If false, the translated code will be returned as a string.