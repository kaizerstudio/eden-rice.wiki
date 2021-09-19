Remember: cài đặt ``ccls`` trước.
Sau đó nhập ``:CocConfig`` và thêm đoạn này vào:
```json
{
  "languageserver": {
      "ccls": {
            "command": "ccls",
            "filetypes": ["c", "cpp", "objc", "objcpp"],
            "rootPatterns": [".ccls", "compile_commands.json", ".vim/", ".git/", ".hg/"],
            "initializationOptions": {
                     "cache": {
                                "directory": "/tmp/ccls"
                              },
                     "highlight": {
                                "lsRanges": true
                      }
                   }
          }
    }
}
```