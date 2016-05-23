    #!/usr/bin/python
    
    # author: Regis LELOUP <regis.leloup@colombbus.org>
    # date: 2016/05/20
    # version: 2 
    # Licence: gnu GPL 3.0 
    
    import json
    
    from pprint import pprint
    
    CONFIGJSON = "/home/declick/www/client/resources/config.json"
    CONFIGJSONDIST = "/home/declick/www/client/resources/config.dist.json"
    
    def updateJson():
     # get old version from the config.json
     jsonFile = open(CONFIGJSON, "r")
     dataOld = json.load(jsonFile)
     jsonFile.close()
    
     oldversion = dataOld["cache-version"]
     newversion = oldversion+1
     
     # get file content from config.json.dis
     jsonFile = open(CONFIGJSONDIST, "r")
     dataDist = json.load(jsonFile)
     jsonFile.close()
     
     # update key / value in dist with config.json values
     for key, value in dataDist.items():
       if key not in dataOld:
    	dataDist[key] = value
       else:
        dataDist[key] = dataOld[key]
     
     dataDist["cache-version"] = newversion 
     
     # print (json.dumps(dataDist))
     
     # inject content in 'config.json'
     jsonFile = open(CONFIGJSON, "w+")
     jsonFile.write(json.dumps(dataDist, sort_keys = False, indent = 4))
     jsonFile.close()
    
     print '\nIn: '+ CONFIGJSON
     print 'Declick client cache-version in json: ' + str(oldversion) + ' > ' + str(newversion)  + '\n'
    
    
    updateJson()