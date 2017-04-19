## BACKGROUND & OBJECTIVE
### Context
sellers need to write descriptions for their items manually
### Objective
generate item description automatically
### Problem
* need to prove that item description influences without shop, item effect
* need to generate sentences
### Proposed Solution
* build a regressor that explains the sales with linguistic features
* build a model that remove shop/item effect and find the part of sentences that contributes to sales
* build a model that generate a natural sentences based on item attributes

## SCOPE
### HIGH LEVEL PRODUCT FEATURES 
1. a model that can find influential keywords in each category  
2. a model that can find influential part of sentences (i.e. multiple keywords) in each category 
3. a model that can generate a item description based on its attributes 
### HIGH LEVEL NON-FUNCTIONAL REQUIREMENTS
* the computation can be done on offline - no real-time generation required 
### HYPOTHESIS
* models can generate the sentence consisting of only seen keywords.
* human evaluation will be necessary

## OUT OF SCOPE
* 100% natural item descriptions

## DELIVERABLES
* Business : influential keywords (スペジャルだ、一品だ) (1), influential writing style (2), automatically generated descriptions (3) 
* Scientific : paper, patent

## SUCCESS CRITERIA
1. Sales increase of items with descriptions containing influential keywords and writing style
2. Coverage of automatically generated & human approved item description

## CONSTRAINT AND RISK
## CLIENTS
1. Ichiba ECC
2. Rakuma
3. Ichiba UX (BIS)

## TIMELINE

## TEAM MEMBER