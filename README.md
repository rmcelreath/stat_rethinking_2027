Statistical Rethinking (2027 Edition)
===============

Instructor: Richard McElreath

Location: MPI-EVA 2nd floor lecture hall (the big one)

Dates: 8 January to 13 March 2026

Beginner section: Fridays 10am-11am

Experienced section: Fridays 1pm-2pm

# Split Beginner and Experienced Sections

Like last year, I am splitting the course into two sections: Beginner and Experienced. See details under [Lectures](#lectures) below.

I will do in-person lectures at MPI-EVA. There is no remote enrollment. But I will record lectures and make them available to the general public.

# Purpose

This course teaches statistics, but it focuses on scientific models. The unfortunate truth about data is that nothing much can be done with it, until we theorize about what caused it. Therefore the meaning of any statistical estimate depends upon assumptions outside the data and statistical model. So we will prioritize these outside assumptions: causal models, how to analyze them, and how to use them to construct scientifically meaningful statistical procedures. We will use Bayesian data analysis to connect scientific models to data. And we will learn powerful computational tools for coping with high-dimension, imperfect data of the kind that biologists and social scientists face.

This is not a theory course that focuses on theorems and proofs. It is a practical course that focuses on reliable and reproducible statistical workflow.

# Who can take it?

Open to members of MPI-EVA, MPI-CBS, iDiv, Uni-Leipzig, and all the other scientific research institutes in Leizpig and the surrounding area. If you can physically get yourself to the lecture hall, and you are willing to keep up with the homework, then you are welcome.

Prerequisite is some experience with scripting in a language like R or Python. You don't really need any prior statistical training.

# How to Enroll

Just show up at the lecture of your choice. If you complete all the homework for either section, you can have course credit.

# Lectures

Beginner section: Fridays 10am-11am

Experienced section: Fridays 1pm-2pm

There will be 10 weeks of instruction. The lectures will be in person, 2nd floor lecture hall MPI-EVA. I will teach separate "beginner" and "experienced" sections. 

The beginner section is for people new to causal inference and Bayesian regression modelling. It will cover about the first half of my book. 

The experienced section is for people have had the course before but maybe lost steam in the second half. It will start with multilevel models and end on dynamic time series models based on Markov processes and differential equations.

# Format

We'll use the 2nd edition of my book, <[Statistical Rethinking](https://xcelab.net/rm/statistical-rethinking/)>. I'll provide a PDF of the book to enrolled students.

There will be one set of homework problems each week for each section. If you make an good attempt on all 10, you can have transferrable course credit.

# Calendar & Topical Outline

There are 10 weeks of instruction. Links to lecture recordings will appear in this table. Weekly problem sets are assigned each week and due the next week. Late work is always acceptable. But keeping up is in your own interest.

There is a set of recorded lectures from 2026 that might also be of use, either as a supplement to in-person lectures or for review. Full lecture playlist: <[Statistical Rethinking 2026 Playlist](https://www.youtube.com/playlist?list=PLDcUM9US4XdNOlqSyhe38US8mFgmqzI14)>

| Week ## | Meeting date | Section | Topic | Reading |
| ------- | ----------- | ---------- | ------------------------- | ------------|
| 01 | 8 January  | Beginner    | Introduction | Chapters 1 & 2 
|    |            | Experienced | Multilevel Models | Chapter 12 
| 02 | 15 January | Beginner    | Garden of Forking Data | Chapters 2 & 3
|    |            | Experienced | Adventures in Covariance | Chapter 13 
| 03 | 22 January | Beginner    | Geocentric Models | Chapter 4
|    |            | Experienced | Correlated Features | Chapter 13 
| 04 | 29 January | Beginner    | Categories & Curves | Chapter 4
|    |            | Experienced | Social Networks | Chapter 14 
| 05 | 5 February | Beginner    | Elemental Confounds | Chapter 5
|    |            | Experienced | Gaussian Processes | Chapter 14 
| 06 | 12 February | Beginner   | Good and Bad Controls | Chapter 6
|    |             | Experienced | Measurement Error | Chapter 15 
| 07 | 19 February | Beginner    | Overfitting | Chapter 7
|    |             | Experienced | Missing Data | Chapter 15 
| 08 | 26 February | Beginner    | Markov chain Monte Carlo | Chapters 9 & 10
|    |             | Experienced | Generalized Linear Madness | Chapter 16 
| 09 | 5 March    | Beginner    | Modeling Events | Chapters 10 & 11
|    |            | Experienced | Hidden Markov Models | 
| 10 | 12 March   | Beginner    | Multilevel Models | Chapter 12 
|    |            | Experienced | Confounds and Sensitivity Analysis | 

# Coding

This course involves a lot of scripting. Students can engage with the material using either the original R code examples or one of several conversions to other computing environments. The conversions are not always exact, but they are rather complete. See list and links at (https://xcelab.net/rm/)

For those who want to use the original R code examples in the print book, you need to install the `rethinking` R package. The code is all on github <https://github.com/rmcelreath/rethinking/> and there are additional details about the package there, including information about using the more-up-to-date `cmdstanr` instead of `rstan` as the underlying MCMC engine.

# Homework and solutions

I will also post problem sets and solutions. Check the folders at the top of the repository.




