# Questions:
* What is the process to convert raw data to a phased image
    -> Outlined through the dual clock model in section iii. Will require more investigation
* Do we need to store the pictures?
    -> The pictures are used for training but afterwards they aren't needed. If we use the dataset, we won't need to keep new pictures. However, if we want to improve the model later on, this is something we will have to store.
* How are we to collect and measure the data on the client-side
    -> Using primarily JavaScript. JS does not do the USB-polling, that is done by the machine, but it will help receive and collect the information once paired with the Date.now() functionality. The green and purple arrows are not perfectly on top of each other. We are looking at this time difference.
* How does our diagram look?
    -> It makes sense now. Obviously, training the model is not captured in the flow but otherwise it's ok.

# Tasks:
0. [ ] Understand Phase Image Generation (Feb. 1)
1. [ ] Frontend creation (Feb. 1)
2. [ ] Model creation and training (Feb. 13)
3. [ ] Plan for integration API (Feb. 13)

# Notes
* We may be able to make use of LLMs to help us understand some of the steps.
* This could be use as the second step verification after email and password entry
    * If the vector is sufficiently close by style AND
    * The user has entered the correct information.
    * Even if the fingerprint isn't the first closest match, it is only used to supplement the primary credentials.
* The focus for the next week is pushing along the Phase Image generation understanding and development.
* We need to make sure that we are also getting similar values as the dataset when we collect user data
    * If we are unable to do so, we may face challenges in vector creation, matching, results, etc. 

# Links:
