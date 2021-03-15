*Note: The checklists have been blocked so they can be easily copied and pasted into a merge request or issue comment. This syntax will generate a list with checkable boxes, but the reviewer should include notes preferably using emphasis such as the double underscore '\_\_' as an added means of permanence since in some cases other users can alter the state of the checkbox.*

# Issue Review Checklist
This checklist is for initial adding of an issue.
```
Issue Review Checklist
- [ ] 1. Is it tagged with a type: defect or improvement?
- [ ] 2. Is it tagged with a priority: critical, normal or minor?
- [ ] 3. If it is a defect, can it cause wrong results for users? If so an email needs to be sent to the users.
- [ ] 4. Is a rationale provided? (Such as explaining why the improvement is needed or why current code is wrong.)
```

__Please be sure to address each item in a comment on the issue.__

# Peer Review Checklist for Merge Requests
This is for any merge.
```
Merge Review Checklist
- [ ] 1. Review all computer code.
- [ ] 2. Make sure the Modelica and Python code and commenting standards are respected (camelBack, etc.) - See on the [wiki](https://hpcgitlab.inl.gov/idaholab/raven/wikis/Developer_Information#python-code-standard) for details.
- [ ] 3. Automated test on the branch must pass.
- [ ] 4. If significant functionality is added, there must  be tests added to check this. Tests should cover all possible options.  Multiple short tests are preferred over one large test. 
- [ ] 5. The merge request must reference an issue.  If the issue is closed, the issue close checklist shall be done.
```

__Please be sure to address each item in a comment on the merge request.__

# Issue Close Checklist
This is for anytime an issue is closed.

```
Issue Closure Checklist
- [ ] 1. If the issue is a defect, is the defect fixed?
- [ ] 2. If the issue is a defect, is the defect tested for in the regression test system?  (If not explain why not.)
- [ ] 3. If the issue can impact users, has an email to the users group been written (the email should specify if the defect impacts stable or master)?
- [ ] 4. If the issue is being closed without a merge request, has an explanation of why it is being closed been provided?
```

__Please be sure to address each item in a comment on the issue.__
