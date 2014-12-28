The following code is an example of how to verify that the user exists on the bridge so that we can connect. If the user does not exist then we create it.

    import sys                                                                          
    from beautifulhue.api import Bridge                                                 
    username = 'beautifulhuetest'                                                       
    bridge = Bridge(device={'ip':'192.168.1.5'}, user={'name':username})                
                                                                                    
    def createConfig():                                                                 
        created = False                                                                 
        print 'Press the button on the Hue bridge'                                      
        while not created:                                                              
            resource = {'user':{'devicetype': 'beautifulhuetest', 'name': username}}    
            response = bridge.config.create(resource)['resource']                       
            if 'error' in response[0]:                                                  
                if response[0]['error']['type'] != 101:                                 
                    print 'Unhandled error creating configuration on the Hue'           
                    sys.exit(response)                                                  
            else:                                                                       
                created = True                                                          
                                                                                    
    def getSystemData():                                                                    
      resource = {'which':'system'}                                                     
      return bridge.config.get(resource)['resource']                                    
                                                                                    
    def main():                                                                         
      response = getSystemData()                                                        
                                                                                    
      if 'lights' in response:                                                          
          print 'Connected to the Hub'                                                  
          print response['lights']                                                      
      elif 'error' in response[0]:                                                      
          error = response[0]['error']                                                  
          if error['type'] == 1:                                                        
              createConfig()                                                            
              main()                                                                    
                                                                                    
    main()                                                                              
                                                                                    
    # Uncomment this to force the cretion of a user on each run (useful for debugging)  
    #resource = {'user':{'name': username}}                                              
    #bridge.config.delete(resource)                                                      