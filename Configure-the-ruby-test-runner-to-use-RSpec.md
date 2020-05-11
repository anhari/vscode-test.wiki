To use RSpec with the ruby test runner, set the following settings in VS Code:

```jsonc
{
  // ...
  "vscode-test.rubyTestCommand": "bin/rspec",
  "vscode-test.rubyTestDirectory": "spec",
  "vscode-test.rubyTestPattern": "_spec.rb"

  // optional settings for 'all' test runners
  "vscode-test.runAllTestsCommand": "bin/rspec spec",
  "vscode-test.runAllUnitTestsCommand": "bin/rspec --exclude-pattern 'spec/features/**/*_spec.rb'",
}
```