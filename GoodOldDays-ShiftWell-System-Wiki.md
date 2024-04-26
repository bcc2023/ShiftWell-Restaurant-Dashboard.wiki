
### Project Understanding

* **Overview**:

The GoodOldDays ShiftWell System is designed to tackle the significant challenge of manpower optimization in the hospitality and F&B sectors. This initiative arises from the need to address fluctuating customer demands, peak service hours, and high employee turnover rates, which are prevalent issues in these industries. The project aims to deploy advanced data-driven solutions to enhance the quality of service while minimizing operational costs through effective workforce management.

* **Scope and Requirements**:

The GoodOldDays ShiftWell System project aims to achieve the following objectives:

#### Front-end:
1. **Dashboard Interface:** Design and develop an intuitive and responsive dashboard interface with clear navigation for easy access to essential functionalities.
   
2. **Customization Options:** Provide users with options to choose from minimization objectives in producing recommended schedules. Provide users with the employee database to easily manage employee information.
   
3. **Interactive Visualizations:** Implement interactive charts and graphs to present scheduling, forecasting, and dashboard in a user-friendly and engaging manner.
   
4. **User Experience Enhancements:** Focus on visual clarity and organization to enhance usability and engagement, ensuring a seamless and enjoyable experience for users.

#### Back-end:
1. **Visitor Forecasting:** Develop models and algorithms to accurately predict visitor demand based on historical data and trends, facilitating informed decision-making for staff scheduling and resource allocation.
   
2. **Automated Scheduling:** Build functionality to automate staff scheduling processes based on predicted demand and compliance rules, optimizing workforce management and operational efficiency.
   
3. **Workload Balancing:** Implement algorithms to balance workload and effectively manage staff schedules, ensuring equitable distribution of tasks and resources.

4. **Database Management:** Implement MySql database for robust employee information management to facilitate scheduling recommendation. 

#### Connecting Frontend and Backend:
**Frontend and Backend APIs and Services:** Develop scalable Flask APIs with RESTful Design to support seamless data retrieval, manipulation, and storage, ensuring robust and efficient communication between frontend and backend components.





***


### Planning and Organization

* **Milestones and Timeline**:

Requirement gathering (week 8): 
Both Backend and Frontend: Define objectives and research on the relevant technical expertise for frontend and backend.

Planning and data prep (week 9): 
Backend: Finalise the architecture for the system. Data preparation and preprocessing.
Frontend:  Finalise the webpage design and intended effect on interaction 

Model and dashboard development (week 10-11): 
Backend: Create the prediction model. Create the database. 
Frontend: Build real-time API and webpage html.

Integration and Testing (week 12): 
Both Backend and Frontend: Integration of the frontend and backend. Deploy system. Conduct final testing and bug fixing. 



* **Task Allocation**

Frontend: 

1. Cao Han works on api building and employee 

2. Beichen works on css and Demand Forecast page

3. Boyu works on Dashboard page

4. Jiamin works on Recommended Schedule page

Backend: 

1. Feiyang works on exploratory data analysis, synthetic data generation, api building, and docker containerization

2. Yanyan works on the model of schedule generators, cleaning and scraping of weather data for prediction.

3. Ju Xue works on the time series prediction model for visitor counts, including weather scraping, data processing, model building and tuning.

4. Sicheng works on docker containerization

***

### Research and Analysis
* **Extensive Data Analysis**:
The team employed rigorous data analysis methodologies to understand and predict customer behavior and demand. By examining historical sales data, weather patterns, and event schedules, the project developed a nuanced understanding of factors impacting customer volume. This comprehensive research allowed for the creation of accurate demand forecasting models that are pivotal for effective staff scheduling.

* **Utilization of Predictive Analytics**:
Advanced predictive analytics tools were utilized to process and analyze large datasets, identifying trends and patterns that could influence staffing needs. The team integrated these insights into the dashboard, providing managers with real-time data on expected customer flows, thereby enabling proactive management of resources.

* **Collaborative Research Approach**:
Collaboration with industry experts and stakeholders ensured that all research activities were aligned with real operational needs and challenges. Regular feedback sessions helped refine the data models and analytics, ensuring their relevance and accuracy in a dynamic business environment.

We gathered feedback from a random sample of interviewees who were already familiar with our project's goals, and they praised the usability and dynamic features of our system's interface. In response to their valuable insights, we have upgraded the Employee Management page by setting an age limit and establishing a positive wage range to maintain data integrity and adhere to labor laws. On the Schedule page, we replaced the generic "Day 1 to Day 7" labels with actual dates starting from today, making the planning process more realistic and user-friendly. Additionally, we've included a comprehensive description of the Default schedule option to clarify the logic behind the automated scheduling, giving users a better understanding of how it functions.

Due to incomplete data within our project dataset, we have supplemented our analysis by incorporating additional data from external sources. Utilizing the dataset provided for the Kaggle competition 'Recruit Restaurant Visitor Forecasting', we aim to uncover underlying patterns and gaininsights from visitor count data, thus construct a synthetic dataset that simulates the scenario for the GoodOldDays restaurant. The data originates from two distinct sources: Hot Pepper Gourmet (hpg) and AirREGI/Restaurant Board (air). We conducted separate analyses for each site to identify and extract patterns most relevant to our application.

The analysis of the data from the Hot Pepper Gourmet (hpg) site reveals a consistent pattern of visitor volume over time, with notable spikes, particularly in December 2016. Hourly analysis shows two distinct peaks corresponding to lunchtime (12 PM) and dinnertime (6-7 PM).

Similarly, the analysis of data from the AirREGI/Restaurant Board (air) site demonstrates a consistent pattern of visitor volume, with peaks during lunch and dinner times. Additionally, it reveals that Fridays and weekends are the busiest days, while Mondays and Tuesdays have the lowest median daily visitor counts. December emerges as the month with the highest restaurant visits, and there is consistent activity during the spring season.

![hpg1](https://github.com/bcc2023/ShiftWell-Restaurant-Dashboard/assets/103088135/1d5c3d72-c1e9-47a9-a49c-6289b295fcd3)
![hpg2](https://github.com/bcc2023/ShiftWell-Restaurant-Dashboard/assets/103088135/8955cbb5-70a5-48ca-b840-3fb8054d86e4)
![air3](https://github.com/bcc2023/ShiftWell-Restaurant-Dashboard/assets/103088135/0345b26c-e64c-48d0-9391-350a5deaf425)
![air4](https://github.com/bcc2023/ShiftWell-Restaurant-Dashboard/assets/103088135/681ca627-c776-4124-8dc5-527512b8ac79)

For synthetic data generation, we designed a prompt to outline the process of generating synthetic data that conforms to specified criteria. Key elements include defining the time frame for data generation, structuring the data frame, and incorporating contextual factors such as public holidays and visitor patterns observed in previous stages. To ensure realism, lower and upper bounds for visitor counts during public holidays and regular days are set.

The generation process utilizes the g4f library, enabling text generation via various GPT models. Data is generated incrementally to prevent loss due to connection errors, and random integers from [-10, 10] are added to each day's synthesized visitor count to reduce potential bias.

In the `synthetic_visit_hourly_data.csv file`, it's assumed that the restaurant operates from 10AM to 10PM daily, with higher visitor counts expected between 6PM and 8PM due to events. Hourly visitor counts are simulated by adding two skewed normal distributions to each day, reflecting the observed pattern of two peak hours per day as identified in the External Data Exploration stage.



* **References**:

- https://www.predicthq.com/events/lstm-time-series-forecasting
- https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-its.2016.0208
- https://www.kaggle.com/competitions/recruit-restaurant-visitor-forecasting
- http://www.weather.gov.sg/climate-historical-daily/
- https://publicholidays.sg/2023-dates/
- https://publicholidays.sg/2024-dates/
- https://publicholidays.cn/2023-dates/
- https://publicholidays.cn/2024-dates/
- https://publicholidays.in/2023-dates/
- https://publicholidays.in/2024-dates/
- https://developers.google.com/optimization
- https://or-tools.github.io/docs/pdoc/ortools.html

***

### Creativity and Innovation
* **Innovative Scheduling Solutions**:
Our project employs two distinct strategies to schedule employees, tailored to the specific needs of the restaurant. The first strategy, Reduce Cost, and the second, Good Service, each generate unique staff schedules based on the restaurant’s requirements. These modes are trained with different constraints to yield diverse scheduling outcomes.
As for our Dashboard, we’ve incorporated a booking system designed to accommodate walk-in customers without reservations. This feature enhances the ease of restaurant operations for the manager. Additionally, we’ve integrated a weather widget that enables the manager to forecast visitor numbers based on weather conditions. For instance, rainy weather might deter people from visiting Sentosa, resulting in fewer customers. Armed with this information, the manager can strategically decide to let some part-time staff leave early if necessary. This proactive approach ensures optimal staffing levels that align with customer demand.

* **Responsive Design Principles**: Implementing responsive design principles ensures that web applications adapt seamlessly to different screen sizes and devices. By using flexible layouts, fluid grids, and media queries, developers can create a consistent user experience across various devices.

* **Adaptive Features**:
The project team demonstrated innovation by integrating adaptive features such as weather-based scheduling adjustments and real-time booking management. These features allow the system to dynamically respond to sudden changes, ensuring that the business can maintain high service levels under varying conditions.

***

### Technical Skills
The project team managed complex data with high efficiency, utilizing advanced data processing tools and MySQL databases to power both data analysis and the real-time, predictive capabilities of the dashboard. The data management framework was optimized for handling large datasets, crucial for the accuracy of the predictive models.
The software development process was structured around agile methodologies, which facilitated rapid iterations and responsiveness to changing project needs. Front-end development was accomplished using HTML, CSS, and JavaScript, ensuring a robust and responsive user interface. The backend was developed using Node.js, which provided an event-driven architecture ideal for non-blocking asynchronous behaviors, enhancing the system’s scalability and throughput.
System integration was a key focus, with RESTful APIs designed using Node.js and Express framework ensuring seamless communication between the predictive analytics engine, the dynamic scheduling system, and the interactive dashboard. This integration was critical for maintaining efficient operations across different components of the system.
For machine learning capabilities, Python’s skopt (scikit-optimize) library, a Sequential model-based optimization package, was utilized to implement algorithms that enhanced the precision of demand forecasts. This setup ensured that the system was always aligned with the latest data insights, maintaining optimal performance and decision-making accuracy.


***

### Quality of Implementation
* **Adherence to Best Practices**:
The implementation of the ShiftWell System adhered to industry best practices in software development, data security, and user interface design. Rigorous code reviews, consistent coding standards, and comprehensive testing protocols ensured high-quality outputs and reliable system performance.

* **Attention to Detail**:
Quality was evident in every aspect of the system, from user interface elements to backend logic. Attention to detail ensured that even the smallest components contributed positively to the overall user experience and system functionality.

* **System Robustness and Reliability**:
The ShiftWell System was rigorously tested under various operational scenarios to ensure its robustness and reliability. Stress testing, performance testing, and user acceptance testing were conducted to guarantee that the system could handle peak loads and complex operations without faltering.

* **Feedback Integration**:
Throughout the project, feedback from end-users and stakeholders was continuously integrated into the development process. This iterative approach allowed the team to refine the system based on actual user needs and expectations, enhancing overall quality and effectiveness.



***


### Problem Solving

* **Innovative Solutions for Staffing Fluctuations**:
The team leverages the employee database to manage sudden fluctuations in customer volume and staff availability. By integrating the database into the scheduling system, the project ensures that staffing levels are always optimized for both expected and unexpected scenarios, maintaining service quality without incurring unnecessary labor costs.

* **Overcoming Technical Constraints**:
The team faced significant technical constraints, including limitations in data accuracy and availability. Through creative data augmentation techniques and the application of robust error-handling mechanisms, these issues were effectively mitigated, ensuring the reliability of the system’s outputs.

* **Interdisciplinary Approach to Problem-Solving**:
The project benefitted from an interdisciplinary approach, combining insights from data science, software engineering, and operational management to devise holistic solutions. This collaborative effort was crucial in overcoming some of the most challenging aspects of the project, such as integrating real-time data feeds into the predictive models.


***


### Documentation of some important design decisions

* **Taking weather into consideration**:

The consideration of real time weather conditions is reflected in both the frontend and backend ,as we believe it is an integral part of information in decision making of restaurant management. In Frontend, the project team decided to incorporate a weather widget into the dashboard, despite no explicit requirement for such a feature in the initial project specifications. Understanding the significant impact of weather on visitor attendance, particularly in Sentosa, the widget was designed to provide real-time weather forecasts. This enables the restaurant manager to make informed decisions regarding staffing and operational adjustments based on anticipated weather conditions. In Backend, The backend team developed a custom weather data scraper. This scraper autonomously gathers weather data from selected meteorological services and input the information into their model for more accurate results.  By integrating these features, the system not only meets the current needs but also prepares the platform for future scalability and functionality enhancements.

* **Proactive Design Approach**:

Despite the absence of a specific requirement from the manager for an employee information database, the development team chose to implement a comprehensive employee management database. This decision was made to future-proof the system and extend its functionality, allowing for more robust operations such as detailed employee tracking, role management, and future scalability options. This proactive approach not only enhances the system's capabilities but also provides a foundation for potential feature expansions.

* **Comprehensive System Documentation**:

The project's documentation is thorough and meticulously detailed. It covers every aspect of the system, from setup and configuration to user operation and maintenance. This documentation ensures that all users, regardless of their technical proficiency, can effectively interact with the system.

* **Code Documentation and Standards**:

The source code is well-documented with comments and explanations that clarify the purpose and functionality of code blocks. Adherence to coding standards and best practices enhances the readability and maintainability of the code, facilitating easier updates and modifications.

* **User Manuals and Training Materials**:

Detailed instructions to run code is available on GitHub, offering step-by-step guides on how to utilize the system’s features effectively. These materials are designed to help users quickly become proficient in navigating the dashboard and utilizing its various tools for decision-making. The data file and the entry point to input data file are clearly presented in the code directory and code file, enabling easy training with new data for future maintenance of the model.

* **Technical Specifications and API Documentation**:

Technical specifications and API documentation are thoroughly written, providing developers and system integrators with the information needed to understand system interfaces and interactions. This documentation is crucial for ensuring successful integration with external systems and for future expansions of the system’s capabilities.


***


### Testing and Evaluation

* #### Comprehensive Testing Framework
The GoodOldDays ShiftWell System was subjected to a rigorous testing framework to ensure its reliability and effectiveness. This included several phases:

1. **Integration Testing:** Ensured that system modules operated cohesively.
2. **System Testing:** Tested the complete system in an environment that simulated real-world conditions.
3. **User Acceptance Testing (UAT):** Involved end users to validate the system against business requirements.

* #### key Evaluation indicators 


1. **Accuracy of Predictive Models:** Match between system predictions and actual customer volumes.

2. **User Interface Usability:** Feedback from users regarding the dashboard usability.

3. **System Reliability and Responsiveness:** Performance under various operational scenarios.


***


### Presentation and Communication

* #### Effective Information Dissemination

**Detailed Demonstrations:** Showcased system functionalities successfully.

**Strategic Meetings:** Held frequent meetings among members to align project goals.




