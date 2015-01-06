The CycleDash Query Language (CQL) lets you filter and sort variants in an infinite variety of ways:

![CQL in action](https://cloud.githubusercontent.com/assets/98301/5321824/f93dc78a-7c8c-11e4-8ab2-d6956ef76a5a.png)

CQL is modeled after SQL. Here are a few examples of the queries that it supports:

## Basic filtering
```sql
A < 10
B = ABC
A > 10 AND B = "hello world"
```

## Regular expressions
```sql
reference RLIKE '^....$'  % matches 3 base pair deletions 
alternates RLIKE '^....$'  % matches 3 base pair additions
```

## Range restrictions
You can restrict to variants in any range on any chromosome using a special range filter:
```
20:           % all of chromosome 20
20:1234-      % from position 1,234 on chr20 to the end of the chromosome
20:-4,567     % from the start of chr20 to position 4,567
X:345-4,567   % only variants between positions 345 and 4,567 on chr20
```

## Ordering
```sql
ORDER BY A
ORDER BY B DESC
ORDER BY A, INFO.DP ASC
```

## Putting it all together
```sql
A < 10 AND B >= ABC
20:1234- AND A < 10
A <= 10 and X:345-4,567 and B = ABC ORDER BY INFO.DP ASC
```