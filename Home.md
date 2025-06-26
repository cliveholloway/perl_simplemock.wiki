# Looking for peer review and general feedback

I have this repo at a point where I think it will be useful for a quite a few use cases, and would appreciate any feedback - whether it be criticisms, suggestions, of wish lists.

Particularly, I am looking for people who can do the following:

* review the low level code - I overrode the core require, and through some muddling got it to do what I wanted, but would love to hear from someone who can let me know whether I missed anything or have done something that raises red flags

* review the low level DBI driver (DBD::SimpleMock). I built on top of DBD::Nullp, but the DBI architecture is (understandably) very old, and I would love to hear if anything was approached in the wrong way. Eg, have I done the error setting correctly? Are there any red flags?

* anyone trying to improve testing in their own code (this was the reason I started on this). If you have code that is missing unit tests and the idea of this framework appeals to you, I'd love to hear what your experience is in playing with it., Particularly when there's something I haven't explained well in the documentation, or if the implementation has issues with your specific code

Please email any thoughts over to me - clive.holloway@gmail.com

Thanks!