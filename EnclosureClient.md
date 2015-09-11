Example:
<pre>
 /* 
  * This is a sample program to consume the blade server of HP OneView 
  * It invokes APIs of EnclosureClient which is in sdk library to perform GET/PUT/POST/DELETE 
  * operations on enclosure resource 
  */ 

// Main 
     public static void main(final String[] args) throws Exception { 
         init(); 
         EnclosureClientSample client = new EnclosureClientSample(); 
         client.getEnclosureById(); 
         client.getAllEnclosure(); 
         client.createEnclosure(); 
         client.getActiveOaSsoUrl(); 
         client.getEnclosureByName(); 
         client.getActiveOaSsoUrl(); 
         client.updateCompliance(); 
         client.updateConfiguration(); 
         client.updateEnclosureFwBaseline(); 
         client.getEnvironmentalConfiguration(); 
         client.updateEnvironmentalConfiguration(); 
         client.updateRefreshState(); 
         client.updateScript(); 
         client.getScript(); 
         client.getStandbyOaSsoUrl(); 
         client.getUtilization(); 
         client.updateEnclosure(); 
         client.deleteEnclosure();
     }
</pre>