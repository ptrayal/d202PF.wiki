So, after some work, I've begun to work on putting all the code for modules in the newly created modules.c/h files.  This will consolidate it into one place to make it easier to switch between code without it being difficult or too hard-coded.

**Work done so far**:  
* DetermineCampaign - This is used to determine which pantheon is used.
* CampaignWorld - This returns the name of the World the campaign is set in (example: Krynn).
* CampaignName - This returns the name of the Campaign (example: Dragonlance)
* CampaignMaxLanguages - This returns the maximum number of languages based on the campaign.