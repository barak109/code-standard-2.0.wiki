# 1. pull requests

### Short and focused PR's:
 
   A PR should have a [singular focus](https://www.pluralsight.com/blog/tutorials/code-review?minimal=true). It should do one thing and do it well. The best PRs, focuses on a single artifact in the repository and 
   the tests to support the change being made to this artifact. If a change needs to span multiple artifacts, that’s ok, but it’s best to 
   break the changes down to the smallest increment where it can logically stand on its own and be understood by the reviewer.

# 2. Core business logic should be in the BE
   
### A. Makes it easy to transition between UI stacks and Web/Mobile:
  If everything not dealing with the User Experience itself is over a backend service, switching to a different technology stack (say from 
  Angular to React, or from WPF to even Flutter) makes the transition all about upgrading the way your users interact with your interface. 
  This takes away the pain of having to rewrite and re-test hundreds of thousands of lines of business logic in a brand new UI framework or 
  even programming language.

### B. On-the-fly updates and rollbacks under your control:
  While this one mostly applies to external-facing client applications where it may be easier to update the backend than having to deploy a 
  new version of an application across devices

### C. Unlimited processing power:
  BE processing power can handle complected and long-run processing, also it can be clone and maintain, so we don't need to worry about 
  clients interface.


