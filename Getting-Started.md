# Implementing a GIMethod
A model is produced through a training procedure specific to the individual geoinference method, and the model is then used to infer locations for posts with unknown locations. EDIT MENTION HOW DATABASE ACCESS IS SEPARATE FROM THE REST /EDIT

Each geoinference method must consist of two key classes:
* A subclass of GIMethod. Produces a model from training data. 
* A subclass of GIModel. Infers locations for posts with unknown locations

###GIMethod
GIMethod is the abstract base class for all geographical inference systems supported by the geoinference framework. Any geoinference subclass must explicitly subclass it in the method.py file, and implement its two methods: 
* "GIMethod.train_model(...)" 
  * builds a geoinference model using the settings, dataset, and model_dir provided. EDIT The settings can be used by the implementer for greater control over model creation. Dataset selection will be discussed below \EDIT. The model directory refers to where the model will be stored (pickled), and is most likely the current working directory.
  * This method returns a subclass of GIModel specific to the subclass of GIMethod that has implemented this method. 
* "GIMethod.load_model(...)". 
  * GIMethod.load_model unpickles the created model.
  * EDIT Depending on the structure of your geoinference method, you can either use the returned model from GIMethod.train_model or call GIMethod.load_model \EDIT

### GIModel
GIModel contains two methods: GIModel.infer_post_location and GIModel.infer_posts_by_user. When GIModel is subclassed, GIModel.infer_post_location must be implemented, and GIModel.infer_posts_by_user may optionally be implemented. By default, GIModel.infer_posts_by_user calls GIModel.infer_post_location for each post in the list (each post being guaranteed to belong to the same user). 

 
## Examples:

###Jakarta
Jakarta is a baseline method that geolocates everyone in Jakarta, Indonesia (the city with the most Twitter users). 

    
    from geolocate import GIMethod, GIModel

    JAKARTA_LAT_LON = (-6.2000, 106.8)

    class Jakartr_Model(GIModel):
        '''
            A baseline GIModel that says everyone is in Jakarta, Indonesia, the city
            with the most Twitter users.
            '''

        def __init__(self):
        pass


        def infer_post_location(self, post):
            return JAKARTA_LAT_LON


        def infer_posts_by_user(self, posts):

            # Fill the array with Jakarta's location
            locations = []
            for i in range(0, len(posts)):
                locations.append(JAKARTA_LAT_LON)
            return locations


    class Jakartr(GIMethod):
        def __init__(self):
            pass
    
        def train_model(self, setting, dataset, model_dir):
            # Jakarta is fully unsupervised
            return Jakartr_Model()
    
        def load_model(self, model_dir, settings):
            # Jakarta is fully unsupervised
                return Jakartr_Model()

###Accessing the Database
    def train_model(self, setting, dataset, model_dir):
		try:
			self.min_u = setting['min_u']
			cl_type = setting['class']
		except:
			raise RuntimeError, 'Invalid settings.'
		try:
			self.num_term = setting['num_term']
		except:
			self.num_term = 1000

		# data in the form of { class : [ [terms], ... ] , ...}
		data = collections.defaultdict(list)
		tc = set_counter('has locatable geotag(s)') ### counter
		for i, u_posts in enumerate(dataset.user_iter()):
			u_cl = utils.get_data(u_posts, cl_type)
			tc.update(u_cl) ### counter
			if not u_cl: continue
			terms = []
			for post in utils.iter_mess(u_posts):
				terms += utils.get_words(post) 
				self.add_user_terms(terms, u_cl)
			self.add_user(u_cl)
			data[u_cl].append(terms)
		tc.output() ### counter
		
		self.calgari(data)
		model = Calgari_Model(cl_type)

		model.train([(self.get_feature_vector(t), cl) for cl in data for t in data[cl]])

		# save model 
		pickle.dump(model, open(model_dir, "wb"))
		return model

        

        mention_network = dataset.bi_mention_network()

        # For each of the users that we have in the network, see if we can
        # associate that user with a home location.
        all_users = set(mention_network.nodes_iter())
        for user_id, home_loc in dataset.user_home_location_iter():           
            if not user_id in all_users:
                continue
            self.user_to_home_loc[user_id] = home_loc



present a simple example that looks at a user’s location field for NYC
present a simple example that uses the dataset.home_location_iter() and the mention_nethwork() method to infer location from an individual’s neighbors