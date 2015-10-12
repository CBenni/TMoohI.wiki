The `MoohLog` class is a logger that allows for any number of log writers, each logger having its own filters.

## Usage (python)
    
    from MoohLog import MoohLogger, filewriter, consolewriter, eventmessage
    # make a new logger
    logger = MoohLog()
    
    # add a console logger
    consolelog = consolewriter()
    logger.writers.append(consolelog)
    
    # add a file logger
    filelog = filelog()
    # only allow messages with a level of INFO or higher
    filelog.filters = [{"level__ge": MoohLogger.INFO}]
    logger.writers.append(filelog)
    
    # add a websocket logger
    from TMoohIWebSocketLogger import TMoohIWebsocketServer
    websocketserver = TMoohIWebsocketServer(logger, "localhost", 1234, defaultfilter=[{}])
    
    
    # write messages
    import time
    while True:
        logger.debug(eventmessage("test","testing events"))
        logger.error(eventmessage("test","testing errors"))
        logger.info(statusmessage({"dank":"memes","bro":420}))
        time.sleep(1)

## Filters
MoohLog supports filters. These are represented by lists of objects, with a syntax inspired by pythons django: 

    [{"event":"test","level__ge":10},{"type":"status"}]

would accept all messages that are:
    EITHER `test` events AND their `level` is greater or equal to 10 
    OR which are messages with `type` status

In other words, the filters are given in Conjunctive normal form.
Adding a `!` in front of a filter name negates the result. If a filtered property does not exist, the result is taken to be false (true if negated).

These are the available filter comparators: 

| comparator   | description                            |
|--------------|----------------------------------------|
| ge           | greater or equal to (>=)               |
| gt           | greater than (>)                       |
| le           | lower or equal to (<=)                 |
| lt           | lower than (<)                         |
| eq           | equal numbers (==)                     |
| ne           | non-equal numbers (!=)                 |
| exact        | equality (default)                     |
| iexact       | case invariant equality                |
| containedby  | string is contained by the comparison  |
| icontainedby | case-invariant version of containedby  |
| contains     | string contains comparison             |
| icontains    | case-invariant version of contains     |
| startswith   | value starts with the comparison value |
| endswith     | value ends with the comparison value   |

    
    
    
    
    
    