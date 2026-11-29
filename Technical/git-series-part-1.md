# Git series: Do I rebase my branch with mine or merge the mainline into mine? (Part-1)

FOR rebase:
               Reviewers don’t have to see unrelated work/commits in my PR

AGAINST rebase:
               All commits reviewed would be lost since their commit IDs come out to be different

AGAINST merge:
               Reviewers are made to see unrelated work/commits in my PR

FOR merge:
               Commits reviewed stay reviewed since they retain their commit IDs

## Question
1. When these get merged into mainline, do these merge commits again show up there? Or do they magically disappear?