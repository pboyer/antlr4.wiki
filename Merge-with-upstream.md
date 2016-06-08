# Things to do before and possible issues of merging with upstream

1. update license headers and files
2. switch other targets back on in 
  * https://github.com/pboyer/antlr4/blob/master/runtime-testsuite/pom.xml#L72
  * https://github.com/pboyer/antlr4/blob/master/runtime-testsuite/pom.xml#L115
3. merge .travis.yml
4. sign CLA https://github.com/antlr/antlr4/blob/master/contributors.txt
5. delete this wiki page (oh my, I thought this was fork-private.)
6. debate with upstream about final import path 
  * github.com/antlr/antlr4/runtime/Go/antlr
  * gibhub.com/antlr/antlr4-go or similar?
  * something else
  * one of above + remote import path lookup (that html meta tag thing)
7. change import path everywhere (grep pboyer)
8. sync version
  * tool/src/org/antlr/v4/codegen/target/GoTarget.java
  * runtime/Go/antlr/recognizer.go 
9. revert changes to JavaScript tree (how? http://stackoverflow.com/a/10597229 ?)