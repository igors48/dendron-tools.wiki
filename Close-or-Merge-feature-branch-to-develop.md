### if a branch will be just closed or will be merged
- [ ] verify no uncommitted changes   
- [ ] verify that all the needed tests are created (if the branch will be merged)  
- [ ] verify that all the tests passed (if the branch will be merged)  
- [ ] review issue notes, add them as the last comment    
- [ ] review all commits notes, add them as the last comment    
- [ ] review todos (if the branch will be just closed), add them as the last comment     

### if the branch will be merged
- [ ] update the documentation (checking the diff between `develop` and feature branches)
- [ ] create missing or update existing javadoc      
- [ ] verify no uncommitted changes    
- [ ] switch to develop  
- [ ] sync local develop with origin  
- [ ] merge feature branch to develop   
- [ ] update plugins & dependencies 
- [ ] run tests  
- [ ] sync local develop with origin  
- [ ] verify that commits appear in develop origin     

### if a branch will be just closed or will be merged
- [ ] delete the local feature branch  
- [ ] delete the remote feature branch [here](https://github.com/igors48/dendron-tools/branches) 
- [ ] review todos, create follow up issue(s)  
- [ ] review the last comment, create follow up issue(s), add links to the issues to comment and code as well         
- [ ] close the related branch issue 