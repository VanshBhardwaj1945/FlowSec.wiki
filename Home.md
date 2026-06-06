 ---                                                                                                                                                             
  # Welcome to the FlowSec wiki!                                                                                                                                  
                                                                                                                                                                  
  FlowSec is a CI/CD pipeline security analyzer that scans GitHub Actions, GitLab CI, and Azure DevOps configurations for attack vectors. Every finding maps to a 
  MITRE ATT&CK technique and an OWASP CICD Top 10 category.                                                                                                       
                                                           
  ---                                                                                                                                                             
                                                                                                                                                                  
  ## Install                                                                                                                                                      
                                                                                                                                                                  
  **Homebrew (macOS):**
  ```bash                                                                                                                                                         
  brew install VanshBhardwaj1945/flowsec/flowsec                                                                                                                
                                                
  PyPI:
  pip install flowsec                                                                                                                                             
   
  ---                                                                                                                                                             
  Quick Start                                                                                                                                                   

  export GITHUB_TOKEN=your_token_here
  flowsec scan --github --repo owner/repo
                                                                                                                                                                  
  ---
  Pages                                                                                                                                                           
                                                                                                                                                                
  - [[Installation]]
  - [[CLI Reference]]                                                                                                                                             
  - [[Rules]]
  - [[Platforms]]                                                                                                                                                 
  - [[Rule Suppression]]                                                                                                                                        
  - [[Pipeline Gate]]
  - [[HTML Reports]]
  - [[AI Narratives]]                                                                                                                                             
  - [[Homebrew Tap]]
  - [[Contributing]]                                                                                                                                              
                                                                                                                                                                
  ---
  What It Catches
                                                                                                                                                                  
  ┌───────┬────────────────────────────────┬──────────┬───────────┬─────────────┐
  │  ID   │              Rule              │ Severity │   MITRE   │    OWASP    │                                                                                 
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                               
  │ FS001 │ Hardcoded Secret               │ CRITICAL │ T1552.001 │ CICD-SEC-6  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤
  │ FS002 │ Unpinned Action                │ CRITICAL │ T1195.001 │ CICD-SEC-3  │                                                                                 
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS003 │ Excessive Permissions          │ HIGH     │ T1078     │ CICD-SEC-5  │                                                                                 
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS004 │ Missing OIDC                   │ HIGH     │ T1552.004 │ CICD-SEC-6  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS005 │ Pull Request Target            │ CRITICAL │ T1611     │ CICD-SEC-4  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS006 │ Missing Timeout                │ LOW      │ T1499     │ CICD-SEC-10 │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS007 │ Self-Hosted Runner             │ HIGH     │ T1053     │ CICD-SEC-7  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS008 │ Missing Artifact Signing       │ MEDIUM   │ T1553     │ CICD-SEC-8  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS009 │ Unpinned Dependency            │ HIGH     │ T1195.002 │ CICD-SEC-3  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS010 │ Secret in Run Command          │ CRITICAL │ T1552.001 │ CICD-SEC-6  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS011 │ GitHub Context Injection       │ CRITICAL │ T1059.004 │ CICD-SEC-4  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS012 │ Missing Environment Protection │ HIGH     │ T1078     │ CICD-SEC-5  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS013 │ Workflow Dispatch Injection    │ CRITICAL │ T1059     │ CICD-SEC-9  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS014 │ Mutable Container Image        │ MEDIUM   │ T1195.001 │ CICD-SEC-3  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS015 │ Persist Credentials            │ MEDIUM   │ T1552.001 │ CICD-SEC-6  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS016 │ workflow_run Trigger           │ HIGH     │ T1059     │ CICD-SEC-1  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS017 │ Security Scan Silenced         │ MEDIUM   │ T1562.001 │ CICD-SEC-7  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS018 │ Secret as CLI Argument         │ HIGH     │ T1552     │ CICD-SEC-6  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS019 │ Unverified Install Script      │ HIGH     │ T1195.002 │ CICD-SEC-3  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS020 │ Container Running as Root      │ HIGH     │ T1611     │ CICD-SEC-7  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤
  │ FS021 │ Secret in Docker Build Arg     │ HIGH     │ T1552.001 │ CICD-SEC-6  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤
  │ FS022 │ Broad Artifact Upload          │ MEDIUM   │ T1560     │ CICD-SEC-9  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS023 │ Insecure curl                  │ HIGH     │ T1071     │ CICD-SEC-3  │
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS024 │ Privileged Docker Container    │ CRITICAL │ T1611     │ CICD-SEC-7  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS025 │ Env Variables Printed to Logs  │ MEDIUM   │ T1552.001 │ CICD-SEC-6  │                                                                               
  ├───────┼────────────────────────────────┼──────────┼───────────┼─────────────┤                                                                                 
  │ FS026 │ Unguarded Deploy               │ HIGH     │ T1078     │ CICD-SEC-1  │                                                                               
  └───────┴────────────────────────────────┴──────────┴───────────┴─────────────┘                                                                                 
                                                                                                                                                                
  Full rule details: [[Rules]]                                                                                                                                    
                                                                                                                                                                
  ---
  Supported Platforms
                     
  ┌────────────────┬────────────────────────────────────┬───────────────────────────────────┐
  │    Platform    │             Local File             │            Remote Repo            │                                                                     
  ├────────────────┼────────────────────────────────────┼───────────────────────────────────┤
  │ GitHub Actions │ --github --file workflow.yml       │ --github --repo owner/repo        │                                                                     
  ├────────────────┼────────────────────────────────────┼───────────────────────────────────┤                                                                   
  │ GitLab CI      │ --gitlab --file .gitlab-ci.yml     │ --gitlab --repo namespace/project │                                                                     
  ├────────────────┼────────────────────────────────────┼───────────────────────────────────┤
  │ Azure DevOps   │ --azure --file azure-pipelines.yml │ --azure --repo org/project        │                                                                     
  └────────────────┴────────────────────────────────────┴───────────────────────────────────┘                                                                     
   
  ---                                                                                                                                                             
  Links                                                                                                                                                         
       
  - https://github.com/VanshBhardwaj1945/FlowSec
  - https://pypi.org/project/flowsec                                                                                                                              
  - https://github.com/VanshBhardwaj1945/homebrew-flowsec
  - https://github.com/VanshBhardwaj1945/FlowSec/blob/main/SECURITY.md                                                                                            
  - https://github.com/VanshBhardwaj1945/FlowSec/blob/main/docs/FULL_README.md                                                                                    
                                                                                                                                                                  
  ---                                                                                                                                                             
                                                                                                                                                                