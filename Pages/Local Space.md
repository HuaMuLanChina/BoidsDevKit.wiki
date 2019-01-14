## _Summary_

   Local space are used for yaw-roll-pitch style of steering controll.

   Determin how the final rendering vehicles is oriented.

## _Parameters_

### RawLS

    Simple Y up orientation.

### BankingLS

    Simple Banking with Y up.

    * BankingStrength 
  
      With more BankingStrength, the banking angle become more obvious.
	
    * Sensitivity
  
      The tendency for banking. 
	
	  Big value will make banking too esay to proudce unwanted flip motion.
	
### BankingLimitLS

    Banking with Y up. but limit Banking within a range.

    * MinAcc
  
      The minimum acceleration to proudce banking motion.
  
    * MaxAcc
  
      The Maximum acceleration to proudce banking motion.
  
    * MinRoll
  
      MinAcc will final proudce a MinRoll amount of banking motion.
  
      MinRoll = 0 will no banking motion.
  
    * MaxRoll
  
      MaxAcc will final proudce a MaxRoll amount of banking motion.
  
      MaxRoll = 1 will make local up y lays on world xz plane.
  
### HorizontalLS

    Keep local xz alway on world xz plane with a little offset on world y.

    * HorizontalOffset
  
      Offset on world y.
  
### HorizontalLimitLS

    Mapping offset on world y into a range.

    * Min
  
      The lower limit for mapping.
  
    * Max
  
      The Higher limit for mapping.
  
### PerchingLS

    Specail case for Perching simulation.

    Simple banking when flying. 

    Keep a fixed pose when perching and go perching.