 { 

 
20     /** 
21      * The module aids in fetching the enclosure details for the specified 
22      * enclosure resourceId 
23      *  
24      * @param params 
25      *            The RestParams is a structure containing the connection 
26      *            details. 
27      * @param resourceId 
28      *            The resourceId for enclosure as seen in HP OneView. 
29      * @return enclosuresDto, which is a object containing the enclosure 
30      *         details. 
31      */ 
32     public Enclosures getEnclosure(final RestParams params, final String resourceId); 
33 
 
34     /** 
35      * The module aids in fetching the Enclosure details for all Enclosure 
36      * registered under current HP OneView 
37      *  
38      * @param params 
39      *            The RestParams is a structure containing the connection 
40      *            details. 
41      * @return enclosureCollectionDto which is a object containing the 
42      *         collection of enclosure. 
43      */ 
44     public EnclosureCollectionV2 getAllEnclosures(final RestParams params); 
45 
 
46     /** 
47      * The module aids in fetching the enclosure details for the specified 
48      * enclosure name 
49      *  
50      * @param params 
51      *            The RestParams is a structure containing the connection 
52      *            details. 
53      * @param name 
54      *            The resourceName is the enclosure name as seen in HP 
55      * @return enclosuresDto, which is a object containing the enclosure 
56      *         details. 
57      */ 
58     public Enclosures getEnclosureByName(final RestParams params, final String name); 
59 
 
60     /** 
61      * The module aids in creation of enclosure when provided with the enclosure 
62      * details as AddEnclosure object or JsonRequest. It can process the request 
63      * asynchronously or synchronously based on flag input. 
64      *  
65      * @param params 
66      *            The RestParams is a structure containing the connection 
67      *            details. 
68      * @param addEnclosureDto 
69      *            The connection details to fetch enclosure. 
70      * @param aSync 
71      *            Flag input to process request asynchronously or synchronously. 
72      * @param useJsonRequest 
73      *            The JsonRequest body is part of AddEnclosure Object which 
74      *            takes in a String containing the new Enclosure details, which 
75      *            is converted to AddEnclosure Object using adaptor and 
76      *            processed. 
77      * @return taskResource which returns the task status for the process 
78      */ 
79     public TaskResourceV2 createEnclosure(final RestParams params, final AddEnclosureV2 addEnclosureDto, final boolean aSync, 
80             final boolean useJsonRequest); 
81 
 
82     /** 
83      * The module takes in an Enclosure object or JsonRequest and updates the 
84      * existing enclosure based on resource Id. It can process the request 
85      * asynchronously or synchronously based on flag input. 
86      *  
87      * @param params 
88      *            The RestParams is a structure containing the connection 
89      *            details. 
90      * @param resourceId 
91      *            The resourceId for enclosure as seen in HP OneView. 
92      * @param enclosureDto 
93      *            This is a object containing the update to be made to existing 
94      *            Enclosure pointed to by the above mentioned resourceId 
95      * @param aSync 
96      *            Flag input to process request asynchronously or synchronously. 
97      * @param useJsonRequest 
98      *            The JsonRequest body is part of Enclosure Object which takes 
99      *            in a String containing the update to be made, which is 
100      *            converted to Enclosure Object using adaptor and processed. 
101      * @return taskResource which returns the task status for the process 
102      */ 
103     public TaskResourceV2 updateEnclosure(final RestParams params, final String resourceId, final Enclosures enclosureDto, 
104             final boolean aSync, final boolean useJsonRequest); 
105 
 
106     /** 
107      * The module aids in deleting a enclosure for the specified enclosure 
108      * resourceId. It can process the request asynchronously or synchronously 
109      * based on flag input. 
110      *  
111      * @param params 
112      *            The RestParams is a structure containing the connection 
113      *            details. 
114      * @param resourceId 
115      *            The resourceId for enclosure as seen in HP OneView. 
116      * @param aSync 
117      *            Flag input to process request asynchronously or synchronously. 
118      * @return taskResource which returns the task status for the process 
119      */ 
120     public TaskResourceV2 deleteEnclosure(final RestParams params, final String resourceId, final boolean aSync); 
121 
 
122     /** 
123      * This method aids in fetching data that can be used to construct a single 
124      * sign-on URL for an Onboard Administrator. 
125      *  
126      * @param param 
127      *            The RestParams is a structure containing the connection 
128      *            details. 
129      * @param resourceId 
130      *            The resourceId for enclosure as seen in HP OneView. 
131      * @return SsoUrlData, gets the data used for single sign URL for onboard 
132      *         administrator 
133      */ 
134     public SsoUrlData getActiveOaSsoUrl(final RestParams params, final String resourceId); 
135 
 
136     /** 
137      * This method aids in updating the enclosure configuration with that of 
138      * enclosure group script not applicable if enclosure is monitored. 
139      *  
140      * @param param 
141      *            The RestParams is a structure containing the connection 
142      *            details. 
143      * @param resourceId 
144      *            The resourceId for enclosure as seen in HP OneView. 
145      * @param aSync 
146      *            Flag input to process request asynchronously or synchronously. 
147      * @return taskResource which returns the task status for the process 
148      */ 
149     public TaskResourceV2 updateCompliance(final RestParams params, final String resourceId, final boolean aSync); 
150 
 
151     /** 
152      * This method aids in reapplying the enclosure configuration. 
153      *  
154      * @param param 
155      *            The RestParams is a structure containing the connection 
156      *            details. 
157      * @param resourceId 
158      *            The resourceId for enclosure as seen in HP OneView. 
159      * @param aSync 
160      *            Flag input to process request asynchronously or synchronously. 
161      * @return taskResource which returns the task status for the process 
162      */ 
163     public TaskResourceV2 updateConfiguration(final RestParams params, final String resourceId, final boolean aSync); 
164 
 
165     /** 
166      * This method aids in applying the firmware baseline to the enclosure. This 
167      * can be used to update the OA firmware or the OA, logical interconnect, 
168      * and server profiles in the enclosure. Not applicable if enclosure is 
169      * monitored. 
170      *  
171      * @param param 
172      *            The RestParams is a structure containing the connection 
173      *            details. 
174      * @param resourceId 
175      *            The resourceId for enclosure as seen in HP OneView. 
176      * @param fwBaselineConfigDto 
177      *            fwBaselineConfig is the firmware baseline to be applied to the 
178      *            enclosure 
179      * @param aSync 
180      *            Flag input to process request asynchronously or synchronously. 
181      * @param useJsonRequest 
182      *            The JsonRequest body is part of FwBaselineConfig Object which 
183      *            takes in a String containing the update to be made, which is 
184      *            converted to FwBaselineConfig Object using adaptor and 
185      *            processed. 
186      * @return taskResource which returns the task status for the process 
187      */ 
188     public TaskResourceV2 updateEnclosureFwBaseline(final RestParams params, final String resourceId, 
189             final FwBaselineConfig fwBaselineConfigDto, final boolean aSync, final boolean useJsonRequest); 
190 
 
191     /** 
192      * This methods aids in fetching the environmental configuration of the 
193      * enclosure resourceId. 
194      *  
195      * @param param 
196      *            The RestParams is a structure containing the connection 
197      *            details. 
198      * @param resourceId 
199      *            The resourceId for enclosure as seen in HP OneView. 
200      * @return environmentalConfiguration, fetches the environmental 
201      *         configuration of enclosure resource 
202      */ 
203     public EnvironmentalConfiguration getEnvironmentalConfiguration(final RestParams param, final String resourceId); 
204 
 
205     /** 
206      * This methods aids in updating the environmental configuration of the 
207      * enclosure resourceId. 
208      *  
209      * @param param 
210      *            The RestParams is a structure containing the connection 
211      *            details. 
212      * @param resourceId 
213      *            The resourceId for enclosure as seen in HP OneView. 
214      * @param environmentalConfigurationUpdateDto 
215      *            environmentalConfiguration, environmental configuration of 
216      *            enclosure resource specifying the cpu, power value 
217      * @param useJsonRequest 
218      *            The JsonRequest body is part of EnvironmentalConfiguration 
219      *            Object which takes in a String containing the update to be 
220      *            made, which is converted to FwBaselineConfig Object using 
221      *            adaptor and processed. 
222      * @return environmentalConfiguration, fetches the environmental 
223      *         configuration of enclosure resource 
224      */ 
225     public EnvironmentalConfiguration updateEnvironmentalConfiguration(final RestParams param, final String resourceId, 
226             final EnvironmentalConfigurationUpdate environmentalConfigurationUpdateDto, final boolean useJsonRequest); 
227 
 
228     /** 
229      * This method aids in refreshing the enclosure to fix configuration issues. 
230      *  
231      * @param param 
232      *            The RestParams is a structure containing the connection 
233      *            details. 
234      * @param resourceId 
235      *            The resourceId for enclosure as seen in HP OneView. 
236      * @param refreshStateConfigDto 
237      *            refreshStateConfigDto, RefreshStateConfig containing the 
238      *            refresh state details to fix configuration issues. 
239      * @param aSync 
240      *            Flag input to process request asynchronously or synchronously. 
241      * @param useJsonRequest 
242      *            The JsonRequest body is part of FwBaselineConfig Object which 
243      *            takes in a String containing the update to be made, which is 
244      *            converted to FwBaselineConfig Object using adaptor and 
245      *            processed. 
246      * @return taskResource which returns the task status for the process 
247      */ 
248     public TaskResourceV2 updateRefreshState(final RestParams params, final String resourceId, 
249             final RefreshStateConfig refreshStateConfigDto, final boolean aSync, final boolean useJsonRequest); 
250 
 
251     /** 
252      * The module aids in fetching the configuration script for the specified 
253      * enclosure resourceId. 
254      *  
255      * @param params 
256      *            The RestParams is a structure containing the connection 
257      *            details. 
258      * @param resourceId 
259      *            The resourceId for enclosure as seen in HP OneView. 
260      * @return String, the configuration script for the specified enclosure 
261      */ 
262     public String getScript(final RestParams params, final String resourceId); 
263 
 
264     /** 
265      * The module aids in updating the configuration script for the specified 
266      * enclosure resourceId. 
267      *  
268      * @param params 
269      *            The RestParams is a structure containing the connection 
270      *            details. 
271      * @param resourceId 
272      *            The resourceId for enclosure as seen in HP OneView. 
273      * @param scriptData 
274      *            The script data to be updated for enclosure. 
275      * @param aSync 
      *            Flag input to process request asynchronously or synchronously. 
      * @param useJsonRequest 
      *            The JsonRequest body is part of Enclosure Object which takes 
      *            in a String containing the update to be made, which is 
      *            converted to FwBaselineConfig Object using adaptor and 
      *            processed. 
      * @return taskResource which returns the task status for the process 
      */ 
     public TaskResourceV2 updateScript(final RestParams params, final String resourceId, final String scriptData, 
             final boolean aSync, final boolean useJsonRequest); 
 

     /** 
      * This method aids in fetching data that can be used to construct a single 
      * sign-on URL for an Onboard Administrator. 
      *  
      * @param param 
      *            The RestParams is a structure containing the connection 
      *            details. 
      * @param resourceId 
      *            The resourceId for enclosure as seen in HP OneView. 
      * @return SsoUrlData, gets the data used for single sign URL for onboard 
      *         administrator 
      */ 
     public SsoUrlData getStandbyOaSsoUrl(final RestParams params, final String resourceId); 
 
 
     /** 
      * This method aids in retrieving historical utilization data for the 
      * specified enclosure. 
      *  
      * @param param 
      *            The RestParams is a structure containing the connection 
      *            details. 
      * @param resourceId 
      *            The resourceId for enclosure as seen in HP OneView. 
      * @return UtilizationData, specifies the resource data utlization such as 
      *         power, cpu 
      */ 
     public UtilizationData getUtilization(final RestParams params, final String resourceId); 
 } 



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