# Questions:
* Can we contact the guy who wrote the paper and the site?
    - Yes. However, be careful doing so
* Can we use inspiration from his code to help us progress?
    - Yes. However, our own understanding is vital to the project
    - This is done purely to help focus time/resources on core objectives

# Tasks:
0. [x] Create meeting points/questions for vmonaco (Jan. 30)
3. [x] Generate a first phased image (Jan. ~~30~~ 31)
1. [x] Formally Reach-out to vmonaco (Jan. ~~31~~ 30)
2. [ ] Continue and potentially finalize front-end test page (~~Feb. 4~~ #5)
4. [x] Further understand process behind pixel shading in phased images (Feb. 4)


# Notes
* First try to get through the code ourselves
    - Without doing this, we will be cutting ourselves short
    - We may also be waisting the time of involved parties
* By feeding the NN two vectors that are alike, we train it
    - Triplet loss works in a similar way but uses an anchor
        - Ethan has some questions surrounding the implementation of the technique for this case
* Each batch contains 256 samples
    - This comes from 128 devices @ 2 samples a piece
    - Each sample is a phased image generated from ~600 events
* Recall the idea of phased-difference
    - The red wave is the reference frequency
    - The green wave is the true frequency
* Looking at the matrix for phased images
    - N should go up to 600 => columns
    - M is the number of frequencies => rows
        - We don't know the true clock frequency on each device
        - We therefore try a number of difference values

# Links:
