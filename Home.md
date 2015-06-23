# Logging Design

`Enum Levels { ERROR(0), WARN(1), INFO(2), DEBUG(3), DEBUG_HIGH(4), TRACE/DEVELOP(5)}`

`Interface ILogger { methods for each level }`

I was looking up log4j and was wondering if we even need this as a separate project. 
Log4j seems to have the capacity of achieving what we want at this point. 

We could do this, create this as a wrapper project that encapsulates log4j and possibly we can extend further when/if needed ? 

we could stick to log4j naming conventions and so in the long run, if we dont need this we can easily pull it out ?

 http://www.mkyong.com/logging/log4j-hello-world-example/

