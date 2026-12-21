# Night Shift target

This repository is a copy of [expressjs/express](https://github.com/expressjs/express) at tag `v5.3.0`
(commit `cf6722bf`), with its full history and its MIT license. It is a target for
[ProofShift](https://github.com/duongnq2798/proofshift) during the WeMakeDevs Night Shift hackathon
(December 2026). It is not a fork, so no pull request made here can reach the upstream project.

ProofShift's crew picks real SonarQube Cloud issues from this repository, has Tirion fix each one on its
own branch, and merges a pull request only when the SonarQube pull-request quality gate passes and the
project's own checks (`npm run lint`, `npm test`) still pass.

Operator changes on top of `v5.3.0`: this file, and a committed `package-lock.json` so `npm ci` is
reproducible. All other commits on `main` after `v5.3.0` come from ProofShift pull requests.
