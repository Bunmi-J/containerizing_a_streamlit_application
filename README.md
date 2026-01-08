# Project Overview containerizing_a_streamlit_application
The project is about containerizing a streamlit application.  Requirement is to write a dockerfile, build and run docker image for the streamlit application. Then publish the Image to Docker Hub so that team members can pull and run the application on their machines. A user interface to upload CSV files is required. Once a CSV file is uploaded, the application displays: The first five rows of the dataset and summary statistics of numerical columns. 
## Containerizing_a_streamlit_application
-- The application will be containerized using Docker so that it can be easily deployed in a production environment. The Docker image will also be published on Docker Hub to allow team members to pull and run the application on their machines.
-- The streamlit application will have the following functionalities:

			* A user interface to upload CSV files.
			* Once a CSV file is uploaded, the application displays:
			* The first five rows of the dataset.
			* Summary statistics of numerical columns.
			
## Task Instructions
		1. Setup Project Environment
			 --Create a new project directory on your local machine and navigate into it
			-- Clone this repository into the project folder:
		2. Write a Dockerfile
		  -- Create a Dockerfile in the project directory to package the application into a Docker image. The Dockerfile should meet the following requirements:
			-- Use a lightweight Python base image.
			-- Copy and install application dependencies from requirements.txt.
			-- Copy the application code into the image.
			-- Expose port 8501 to allow access to the Streamlit app.
			-- Set the container's entrypoint to run the application using:
			   streamlit run <path/filename.py>
			-- Follow Docker build best practices to leverage Docker’s build cache for efficient image creation.
		3. Build and Run the Docker Image
		   -- Build the Docker image, naming it appropriately:
		
		   -- Run a container from the image, mapping port 8501 from the container to the host.
		
		   -- Verify the application is running:
		
			 -- Open your browser and navigate to:
			    http://localhost:8501
			 -- Upload the student.csv file (available in the repository) to confirm that the application processes data as expected.
		4. Publish the Image to Docker Hub
		   -- Log in to Docker Hub (if not already logged in):
		
		   -- Tag the image to match your Docker Hub repository:
		
		   -- Push the image to Docker Hub

## Deliverables
-- Your Dockerfile.
-- A link to Docker Hub repository containing the published image:
   https://hub.docker.com/repository/docker/bunmij/containerized_streamlit_app/general


