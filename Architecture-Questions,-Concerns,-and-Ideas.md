* Split protocol processing from message assembly
    * Scheduling packets is a relatively centralized activity, but
    * Assembling packets into messages can be done in a data parallel manner.
