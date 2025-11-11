 # Gemini Publishing Checklist (MCP GitHub Tools)                                                                                                                    
                                                                                                                                                                      
  Use this playbook to publish the GenAI course work, upload evidence screenshots + certificate, and add the certification link to your resume via the MCP GitHub     
  tools.                                                                                                                                                              
                                                                                                                                                                      
  ## 1. Prep Workspace                                                                                                                                                
                                                                                                                                                                      
  1. Sync the local course folder so MCP commands can read the latest notebooks, PNGs, and certificate:                                                               
     ```mcp                                                                                                                                                           
     github.fs.scan {"path":"C:/Users/owner/Desktop/CV/Gen AI course"}                                                                                                
     ```                                                                                                                                                              
                                                                                                                                                                      
  2. (Optional) Convert notebooks to HTML/PDF for easier viewing:                                                                                                     
     ```mcp                                                                                                                                                           
     python.run {"cmd":"jupyter nbconvert --to html \"1 - Introduction to Language Models.ipynb\""}                                                                   
     ```                                                                                                                                                              
                                                                                                                                                                      
  ## 2. Create Repo                                                                                                                                                   
                                                                                                                                                                      
  1. Create a public repo named `genai-course-labs`:                                                                                                                  
     ```mcp                                                                                                                                                           
     github.repo.create {"name":"genai-course-labs","private":false,"description":"Hands-On LLM labs + lecture evidence + certificate"}                               
     ```                                                                                                                                                              
                                                                                                                                                                      
  2. Grab the repo clone URL for later reference:                                                                                                                     
     ```mcp                                                                                                                                                           
     github.repo.get {"name":"genai-course-labs"}                                                                                                                     
     ```                                                                                                                                                              
                                                                                                                                                                      
  ## 3. Upload Project Files                                                                                                                                          
                                                                                                                                                                      
  1. Add the eight notebooks:                                                                                                                                         
     ```mcp                                                                                                                                                           
     github.file.upload {"repo":"genai-course-labs","path":"notebooks/1 - Introduction to Language Models.ipynb","localPath":"C:/Users/owner/Desktop/CV/Gen AI        
  course/1 - Introduction to Language Models.ipynb"}                                                                                                                  
     ```                                                                                                                                                              
     *(repeat for files 2–8)*                                                                                                                                         
                                                                                                                                                                      
  2. Add lecture screenshots to `evidence/`:                                                                                                                          
     ```mcp                                                                                                                                                           
     github.file.upload {"repo":"genai-course-labs","path":"evidence/llm-foundations.png","localPath":"C:/Users/owner/Desktop/CV/Gen AI course/Screenshot 2025-11-    
  11 175739.png"}                                                                                                                                                     
     ```                                                                                                                                                              
     *(repeat for the other three PNGs)*                                                                                                                              
                                                                                                                                                                      
  3. Upload the completion certificate:                                                                                                                               
     ```mcp                                                                                                                                                           
     github.file.upload {"repo":"genai-course-labs","path":"evidence/anandharajan-genai-certificate.png","localPath":"C:/Users/owner/Desktop/CV/Gen AI course/        
  Anandharajan GenAI Certificate.png"}                                                                                                                                
     ```                                                                                                                                                              
                                                                                                                                                                      
  4. (Optional) Include converted HTML/PDF outputs:                                                                                                                   
     ```mcp                                                                                                                                                           
     github.file.upload {"repo":"genai-course-labs","path":"exports/ch01-intro.html","localPath":"C:/Users/owner/Desktop/CV/Gen AI course/1 - Introduction to Language
  Models.html"}                                                                                                                                                       
     ```                                                                                                                                                              
                                                                                                                                                                      
  ## 4. Add README + Evidence Index                                                                                                                                   
                                                                                                                                                                      
  1. Create `README.md` summarizing the course and linking notebooks/screenshots/certificate:                                                                         
     ```mcp                                                                                                                                                           
     github.file.write {"repo":"genai-course-labs","path":"README.md","content":"# GenAI Course Labs\n\n## Contents\n- Chapter 1 …\n"}                                
     ```                                                                                                                                                              
                                                                                                                                                                      
  2. Append evidence table with clickable links (GitHub automatically renders relative links):                                                                        
     ```mcp                                                                                                                                                           
     github.file.write {"repo":"genai-course-labs","path":"README.md","append":true,"content":"## Evidence\n| Module | Resource |\n| --- | --- |\n| LLM Foundations   
  & Projects | [Screenshot](evidence/llm-foundations.png) |\n| Prompt Engineering | [Screenshot](evidence/prompt-engineering.png) |\n| Semantic Search & RAG          
  | [Screenshot](evidence/semantic-search.png) |\n| Multimodal LLMs | [Screenshot](evidence/multimodal-llms.png) |\n| Completion Certificate | [PNG](evidence/        
  anandharajan-genai-certificate.png) |\n"}                                                                                                                           
     ```                                                                                                                                                              
                                                                                                                                                                      
  3. Include environment instructions:                                                                                                                                
     ```mcp                                                                                                                                                           
     github.file.write {"repo":"genai-course-labs","path":"requirements.txt","content":"transformers>=4.40.1\naccelerate>=0.27.2\nsentence-                           
  transformers\nopenai\ndatasets\n"}                                                                                                                                  
     ```                                                                                                                                                              
                                                                                                                                                                      
  ## 5. Commit and Verify                                                                                                                                             
                                                                                                                                                                      
  1. Stage everything:                                                                                                                                                
     ```mcp                                                                                                                                                           
     github.repo.stage_all {"repo":"genai-course-labs"}                                                                                                               
     ```                                                                                                                                                              
                                                                                                                                                                      
  2. Commit with context:                                                                                                                                             
     ```mcp                                                                                                                                                           
     github.repo.commit {"repo":"genai-course-labs","message":"Add GenAI course notebooks, evidence, and certificate"}                                                
     ```                                                                                                                                                              
                                                                                                                                                                      
  3. Confirm tree (look for `notebooks/`, `evidence/`, `exports/`, `README.md`, `requirements.txt`):                                                                  
     ```mcp                                                                                                                                                           
     github.repo.tree {"repo":"genai-course-labs"}                                                                                                                    
     ```                                                                                                                                                              
                                                                                                                                                                      
  4. Share the HTTPS URL (e.g., `https://github.com/<user>/genai-course-labs`) for your resume and LinkedIn.                                                          
                                                                                                                                                                      
  ## 6. Resume/LinkedIn Update                                                                                                                                        
                                                                                                                                                                      
  1. Add to Certifications:                                                                                                                                           
     ```text                                                                                                                                                          
     Hands-On Large Language Models — Self-paced (2025)                                                                                                               
     • Completed 12 video modules + 8 lab notebooks covering LLM deployment, classification, semantic search, prompt engineering, RAG, and multimodal models.         
     • Repo & artefacts (labs + certificate): https://github.com/<user>/genai-course-labs                                                                             
     ```                                                                                                                                                              
                                                                                                                                                                      
  2. If LinkedIn supports credential media, attach the certificate link:                                                                                              
     ```text                                                                                                                                                          
     Credential URL: https://github.com/<user>/genai-course-labs/blob/main/evidence/anandharajan-genai-certificate.png                                                
     ```                                                                                                                                                              
                                                                                                                                                                      
  3. Optionally reference a key project in the Projects section with the same repo link. 