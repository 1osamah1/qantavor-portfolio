# How these projects are built and checked

I do not write code by hand. My role is to decide what a tool must do, direct AI coding agents to build it, and require evidence before anything is trusted. This is the same discipline I bring to AI adoption in an organisation.

## 1. Start from a clear use case
Each project starts with a written brief: the problem, who uses the tool, what a good result looks like and what is out of scope.

## 2. Build with AI, in small steps
AI coding agents build the software one slice at a time. Every change goes through version control, so it can be reviewed and rolled back.

## 3. Test everything automatically
Each project has its own automated test suite (unit, database, API, interface and end-to-end tests). A build is not accepted while required tests fail.

## 4. Write an evidence pack for each release
Each release gets a short evidence pack: what was tested, on which revision and platform, the exact results, and the limits. Results from different runs are never added together, and gaps are written down rather than hidden.

## 5. Be honest about the stage
Every project states its stage (prototype, MVP, release candidate) and what is not done yet. All testing so far is internal and uses synthetic data.

## 6. Keep it portable
In December 2026 the projects were moved from Windows to Ubuntu Linux, and the test suites were re-run there to confirm they still pass.

[Back to all projects](README.md)
