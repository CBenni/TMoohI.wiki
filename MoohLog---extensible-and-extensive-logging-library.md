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
tbc
    
    
    
    
    
    
    