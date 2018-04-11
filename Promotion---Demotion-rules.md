# Hierarchy View
| Type          | Condition                           | Rule                                |
|---------------|-------------------------------------|-------------------------------------|
| Notebook      | *                                   | Cannot Promote or Demote            |
| Section Group | Parent is a Section Group           | Can Promote to be sibling of parent |
| Section Group | Previous sibling is a Section Group | Can Demote                          |
| Section       | *                                   | Cannot Promote or Demote            |
| Page          | Depth = 1                           | Cannot Promote                      |
| Page          | Depth = 3                           | Cannot Demote                       |
| Page          | Has prior sibling that is a Page    | Can demote                          |

# Page Content View
Only  Heading Tree Items 

| Condition                       | Rule                          |
|---------------------------------|-------------------------------|
| HeadingLevel = 1                | Cannot Promote                |
| HeadingLevel = 6                | Cannot Demote                 |
| Is not first member             | Can Demote                    |
