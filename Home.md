Welcome to the kerubopersonalweb wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WELLCOME TO *kerubo* WEBSITE</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>NAOMI KERUBO PERSONAL WEBSITE</h1>
        <nav>
            <button id="homeBtn">Home</button>
            <button id="aboutBtn">About me</button>
            <button id="contactBtn">Contact me</button>
            <button id="visitUsBtn">Visit Us</button>
            <button id="hobbiesBtn">Hobbies</button>
            <button id="skillsBtn">Skills</button>
            <button id="portfolioBtn">Portfolio</button>
            <button id="testimoniesBtn">Testimonies</button>
            <button id="blogBtn">Blog</button>
            <button id="servicesBtn">Services</button>
            <button id="educationBtn">Education</button>
        </nav>
    </header>
   <button id="fullscreen-btn">Go Fullscreen</button>

    <script>
        document.getElementById('fullscreen-btn').addEventListener('click', function() {
            
            if (document.documentElement.requestFullscreen) {
                document.getElementById('fullscreen-btn').style.display="none";
                document.documentElement.requestFullscreen();
            } else if (document.documentElement.mozRequestFullScreen) { // Firefox
                document.documentElement.mozRequestFullScreen();
                document.getElementById('fullscreen-btn').style.display="none";
            } else if (document.documentElement.webkitRequestFullscreen) { // Chrome, Safari and Opera
                document.documentElement.webkitRequestFullscreen();
                document.getElementById('fullscreen-btn').style.display="none";
            } else if (document.documentElement.msRequestFullscreen) { // IE/Edge
                document.documentElement.msRequestFullscreen();
                document.getElementById('fullscreen-btn').style.display="none";
            }
        });
    </script>
    <main>
        <section id="home" class="content">
            <h2>kerubo personal official Website</h2>
            <img src="IMAGE 2.jpg" alt="kerubo" class="profile-pic">
            <ul>
                <li>My name is Naomi Kerubo.</li>
                <li>Born in 2000.</li>
                <li>Age 24 years old.</li>
            </ul>
        </section>

        <section id="about" class="content">
            <center>
            <h2>About Me</h2>
            <p>
<h2>Hi, I'm Kerubo!</h2>
<pre>
    I'm a passionate web developer with a background in mulimedia. my jorney 
    began with a fascination for crearting dynamuic, interactive experince with 
    a strong foundation inmultimedia, i bring a unique perspective to 
    web development, combining creative designs with teachnical process.
    
    <h2>My experties</h2>
     I specialised in creating engaging website and applicationn that not only 
     look greate but also fucntion seamlessly.
     my sckills include:
     <ol>
        <li>front-end Development</li>
        HTMl,CSSand javascript togerther with mordern frameworks  
        like vue, react and bootstrap.
        <li>Back-end</li>
        Buildind robust server side aplication with node.js and databases.
        <li>responsive desighns.</li>
        Ensurering yout site looks perfect in any device.\
        <li>UX/UI Designs</li>
        creating interactive and visual apealling user experinces.
     </ol>
     <h3>My Work</h3> 
     <pre>
        All my my projects can be found under the handle kerubo.
        whatever you're looking for Portfolio site, personal blog, or a full 
        portfolio site ap[lication my goal is to deliver high quality, inovative 
        solutions  that meet your needs.
     </pre>
</pre>
            </p>
            </center>
<pre>
Always exited to collaborate with you.
</pre>
        </section>

        <section id="contact" class="content">
            <h2>Contact Me</h2>
            <pre>
                <p>
                    I’d love to hear from you! Whether 
                    you have a question about web development, 
                    want to discuss a potential project,
                     or simply want to connect, 
                    feel free to reach out using the information below.</p>
            </pre>
            <p>You can reach me via email at <a href="mailto:kerubo@example.com">kerubo@gmail.com.com</a>.</p>
            <style>
                body {
                    font-family: Arial, sans-serif;
                    margin: 0;
                    padding: 0;
                    background-color: #495347;
                    color: #333;
                }
                .container {
                    width: 80%;
                    margin: 0 auto;
                    padding: 20px;
                }
                h1 {
                    text-align: center;
                    color: #333;
                }
                .contact-info, .contact-form {
                    background: #474729;
                    padding: 20px;
                    border-radius: 8px;
                    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
                    margin-bottom: 20px;
                }
                .contact-info h2 {
                    margin-top: 0;
                }
                .contact-info p {
                    margin: 5px 0;
                }
                .contact-info a {
                    color: #007bff;
                    text-decoration: none;
                }
                .contact-info a:hover {
                    text-decoration: underline;
                }
                .contact-form input, .contact-form textarea {
                    width: 90%;
                    padding: 10px;
                    margin: 5px 0 15px;
                    border: 1px solid #ddd;
                    border-radius: 4px;
                }
                .contact-form button {
                    background-color: #007bff;
                    color: #fff;
                    border: none;
                    padding: 10px 15px;
                    border-radius: 4px;
                    cursor: pointer;
                }
                .contact-form button:hover {
                    background-color: #0056b3;
                }
                .social-links a {
                    margin-right: 15px;
                    color: #007bff;
                    text-decoration: none;
                }
                .social-links a:hover {
                    text-decoration: underline;
                }
            </style>
        </head>
        <body>
            <div class="container">
                <h1></h1>
        
                <div class="contact-info">
                    <h2>Get in Touch</h2>
                    <p><strong>Email:</strong> <a href="mailto:keruboneomi@gmail.com">kerubo Naumi</a></p>
                    <p><strong>Phone:</strong> <a href="tel:0791493229">+254-791493229</a></p>
                    <p><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/kerubo-naumi" target="_blank">linkedin.com/in/kerubo-naumi</a></p>
                    <p><strong>GitHub:</strong> <a href="https://github.com/kerubon" target="_blank">github.com/kerubon</a></p>
                </div>
        
                <div class="contact-form">
                    <h2>Contact Form</h2>
                    <form action="your-form-handler-url" method="post">
                        <label for="name">Name:</label>
                        <input type="text" id="name" name="name" required>
                        
                        <label for="email">Email:</label>
                        <input type="email" id="email" name="email" required>
                        
                        <label for="subject">Subject:</label>
                        <input type="text" id="subject" name="subject" required>
                        
                        <label for="message">Message:</label>
                        <textarea id="message" name="message" rows="5" required></textarea>
                        
                        <button type="submit">Submit</button>
                    </form>
                </div>
        
                <div class="social-links">
                    <h2>Follow Me</h2>
                    <a href="https://twitter.com/kerubon" target="_blank">Twitter</a>
                    <a href="https://instagram.com/kerubon" target="_blank">Instagram</a>
                </div>
            </div>
        </section>

        <section id="hobbies" class="content">
            <h2>Hobbies</h2>
            <p>
                In my free time, I love hiking and exploring nature, which helps me recharge and stay creative. 
                I also enjoy cooking, experimenting with new recipes, and hosting dinner parties for friends. 
                These hobbies keep me balanced and inspire my work with fresh perspectives.
            </p></pre>
            <h3>Cooking</h3>
            <p>I love experimenting with new recipes and hosting dinner parties 
                where I can share my culinary creations with friends and family. 
                Cooking allows me to be creative and bring people together.
            </p>
        </pre>
        <pre>
            <h3>Hosting Home Parties</h3>
            <p>
                I enjoy organizing and hosting home parties, creating a welcoming atmosphere,
                 and ensuring that everyone has a great time.
                 My attention to detail and organizational skills shine through in these events.      
            </p>
        </pre>
        <pre>
            <h3>      Piano Playing      </h3>
        <p>
            Playing the piano is a passion
             of mine that brings me joy and helps
              me unwind. I enjoy playing a variety of
               genres and continuously
             challenge myself to learn new pieces.
        </p>
        </pre>

        </section>

        <div class="social-links">
            <a class="social-link" href="https://www.facebook.com/happie.neno?mibextid=ZbWKwl" title="Facebook" target="_blank">Facebook</a>
            <a class="social-link" href="https://www.tiktok.com/@kerubo__?_t=8pifcefG1&_r=1" title="TikTok" target="_blank">TikTok</a>
            <a class="social-link" href="https://www.instagram.com/_ms.kerubo_?igsh=MW1zczE1d3BjcXP3Ng==" title="Instagram" target="_blank">Instagram</a>
            <a class="social-link" href="https://www.linkedin.com/in/naomi-kerubo-092294254" title="linkedin" target="_blank">linkedin</a>
        </div>

        <section id="skills" class="content">
            <h2>Skills</h2>
            <p>
                <p>Welcome! I’m passionate about a variety of fields and bring expertise to several key areas:</p>
                <ul>
                    <li><strong>Programming and Website Development:</strong> Crafting dynamic and user-friendly websites with a focus on innovative solutions.</li>
                    <li><strong>Keyboard Playing:</strong> Proficient in playing and composing music, bringing creativity and harmony to performances.</li>
                    <li><strong>Science Research and Data Analysis:</strong> Conducting thorough research and analyzing data to uncover insights and drive informed decisions.</li>
                    <li><strong>Teaching:</strong> Enjoy sharing knowledge and helping others learn and grow in various subjects.</li>
                </ul>
                <p>And that's just the beginning! If you have any questions or want to collaborate, feel free to reach out using the contact form below. Don't forget to connect with me on social media for updates and more!</p>
                
            </p>
            <header>
                <h1>Geneva Convention on World Peace Speech</h1>
            </header>
        
            <article>
                <section id="introduction">
                    <p>Ladies and gentlemen, esteemed delegates and distinguished guests, it is a privilege to stand before you today at the Geneva Convention on World Peace, a forum that epitomizes the collective aspirations of nations to build a more peaceful and prosperous world for all. As we gather here, we are reminded of the shared values that bind us together as a global community – values of tolerance, understanding, and respect for all humanity.</p>
                </section>
        
                <section id="theme">
                    <h2>The Theme of World Peace</h2>
                    <p>The theme of this convention – World Peace – is a noble and ambitious goal that requires the concerted efforts of all nations, big and small, powerful and vulnerable. In a world plagued by conflict, violence, and injustice, it is imperative that we come together to forge a new path towards peace and stability for all. The challenges we face are immense, but so too are the opportunities for progress and positive change.</p>
                </section>
        
                <section id="challenges">
                    <h2>Challenges We Face</h2>
                    <p>The world we live in today is facing numerous challenges that threaten the stability and security of nations across the globe. From regional conflicts to the rise of extremism, the need for dialogue, collaboration, and diplomacy has never been more urgent. As leaders of our respective countries, it is our responsibility to work towards a future where peace and prosperity are accessible to all.</p>
                </section>
        
                <section id="hope">
                    <h2>Maintaining Hope</h2>
                    <p>But in the face of these challenges, we must not lose hope. We must remember that the power to create a more peaceful world lies within each and every one of us. It is up to us, as leaders and as citizens of the world, to come together in a spirit of cooperation and solidarity, to forge a path towards a more peaceful and prosperous future for all.</p>
                </section>
        
                <section id="commitment">
                    <h2>Our Commitment to Peace</h2>
                    <p>At the heart of our commitment to world peace is the recognition that peace is not simply the absence of war, but the presence of justice, equality, and human rights for all. We must strive to address the root causes of conflict – poverty, inequality, discrimination, and oppression – and work towards creating a world where every individual can live with dignity and respect.</p>
                </section>
        
                <section id="terrorism">
                    <h2>Confronting Terrorism and Extremism</h2>
                    <p>In our pursuit of peace, we must also confront the scourge of terrorism, extremism, and violent extremism that threaten the security and stability of nations around the world. These forces of darkness seek to divide us, to sow fear and mistrust among communities, and to undermine the very foundations of our shared humanity. We must stand united against these threats, and work together to promote a message of tolerance, moderation, and understanding.</p>
                </section>
        
                <section id="international-cooperation">
                    <h2>International Cooperation</h2>
                    <p>One of the key pillars of achieving world peace is through the promotion of international cooperation. By fostering partnerships and alliances with other nations, we can address common challenges, such as climate change, poverty, and terrorism, in a unified manner. It is only through working together that we can create a more peaceful and secure world for future generations.</p>
                </section>
        
                <section id="conflict-resolution">
                    <h2>Conflict Resolution</h2>
                    <p>Furthermore, conflict resolution is essential in maintaining peace and stability. By addressing the root causes of conflicts and finding peaceful solutions, we can prevent violence and bloodshed from escalating. This requires a commitment to dialogue, negotiation, and compromise, even in the face of adversity. It is through these efforts that we can build bridges between nations and create a more harmonious world.</p>
                </section>
        
                <section id="diplomacy">
                    <h2>The Role of Diplomacy</h2>
                    <p>Diplomacy also plays a crucial role in promoting peace and resolving conflicts. By engaging in diplomatic channels and negotiations, we can prevent misunderstandings, build trust, and find common ground with our international partners. Diplomacy is a powerful tool that can help us navigate complex geopolitical landscapes and build lasting relationships based on mutual respect and understanding.</p>
                </section>
        
                <section id="un-charter">
                    <h2>Reaffirming Our Commitment</h2>
                    <p>As we gather here today, let us reaffirm our commitment to the principles of the United Nations Charter, which enshrines the values of peace, cooperation, and mutual respect among nations. Let us rededicate ourselves to the pursuit of disarmament, non-proliferation, and the peaceful resolution of conflicts through dialogue and diplomacy. Let us work together to build a world where the voices of the marginalized and the oppressed are heard, where the aspirations of future generations are nurtured, and where the promise of peace is realized for all.</p>
                </section>
        
                <section id="national-efforts">
                    <h2>National Efforts for Peace</h2>
                    <p>In my country, we have made great strides towards building a more peaceful and inclusive society. Through dialogue, reconciliation, and respect for human rights, we have overcome the divisions of the past and forged a new path towards a brighter future for our people. But we know that our work is far from over. We must continue to strive for peace, justice, and equality, both at home and abroad.</p>
                </section>
        
                <section id="human-rights">
                    <h2>Promoting Human Rights</h2>
                    <p>One of the key pillars of our approach to peacebuilding is the promotion of human rights and the rule of law. We believe that in order to achieve lasting peace, we must respect the rights and dignity of all individuals, regardless of their background or beliefs. By upholding the principles of human rights and the rule of law, we can create a more just and equitable society, where all people can live in peace and security.</p>
                </section>
        
                <section id="sustainable-development">
                    <h2>Sustainable Development and Environmental Conservation</h2>
                    <p>Another crucial element of our approach to peacebuilding is the promotion of sustainable development and environmental conservation. We understand that in order to achieve lasting peace, we must address the root causes of conflict, including poverty, inequality, and environmental degradation. By promoting sustainable development and environmental conservation, we can create a more resilient and peaceful world for future generations.</p>
                </section>
                <style>
                
                  
                    article {
                        padding: 20px;
                    }
                   
                    p {
                        margin: 10px 0;
                    }
                </style>
                <section id="future">
                    <h2>Looking to the Future</h2>
                    <p>We must not shy away from the difficult conversations and tough decisions that lie ahead. We must confront the root causes of conflict and inequality, and work together to build a more just and sustainable world for future generations. We must invest in education, healthcare, and economic opportunity for all, and empower women and marginalized communities to fully participate in the political, social, and economic life of our societies.</p>
                </section>
        
                <section id="commitment-reiteration">
                    <h2>Reiterating Our Commitment</h2>
                    <p>Let me reiterate our nation's unwavering commitment to the cause of world peace. We stand ready to work with our partners and allies around the world to build a more peaceful, just, and sustainable future for all. Let us seize this moment, this opportunity, to make a difference in the world, and to leave a legacy of peace and prosperity for generations to come.</p>
                </section>
        
                <section id="diplomacy-dialogue">
                    <h2>The Power of Diplomacy and Dialogue</h2>
                    <p>But above all, we must never lose sight of the power of diplomacy and dialogue to resolve conflicts and build lasting peace. We must reject the false promises of violence and extremism, and embrace the transformative power of dialogue, negotiation, and compromise. We must work together, as partners and as friends, to build a more peaceful and prosperous world for all. As we look towards the future, it is essential that we continue to prioritize peace and security on the global agenda. By investing in education, promoting human rights, and fostering a culture of tolerance and acceptance, we can create a world where peace is not just a dream, but a reality that we all strive to achieve.</p>
                </section>
        
                <section id="conclusion">
                    <h2>Conclusion</h2>
                    <p>In conclusion, let us remember the words of the great peacebuilder Mahatma Gandhi, who famously said, "Be the change you wish to see in the world." Let us each take up the mantle of peace and justice, and work together to build a more peaceful and prosperous world for all.</p>
                    <p>Thank you.</p>
                </section>
            </article>
        
            <footer>
                <p>&copy; 2024 Geneva Convention on World Peace. All rights reserved.</p>
            </footer>
        </section>

        <section id="portfolio" class="content">
            
            <section id="portfolio">
                <h2>Portfolio</h2>
                <pre>
Wellcome to my portfolio! Here, you'll find 
selection of projects that highlight my 
skills and creativity as a web developer
Each project demostrates my ability to blend
my multimedia desighn with effective solutions.
<ul>featured Projects</ul>
                </pre>
                <div class="portfolio-item">
                    <img src="./langat 1 (334).jpg" alt="E-Commerce Website Redesign">
                    <div class="portfolio-content">
                        <h3>E-Commerce Website Redesign</h3>
                        <p><pre>
                            The system is under construction.
                             I'll let you know when i am done constructing it.
                        </pre></p>
                        <a href="https://www.example.com/project1" class="btn" target="_blank">View Project</a>
                    </div>
                </div>
                <div class="portfolio-item">
                    <img src="./image.jpg" alt="Mobile App for Fitness Tracking">
                    <div class="portfolio-content">
                        <h3>Mobile App for Fitness Tracking</h3>
                        <p><pre>
                            A 3D website for ease of navigation,interacrivity and userbility.
                        </pre></p>
                        <a href="https://www.example.com/project2" class="btn" target="_blank">View Project</a>
                    </div>
                </div>
                <div class="portfolio-item">
                    <img src="./langat 1 (334).jpg" alt="Blog Platform">
                    <div class="portfolio-content">
                        <h3>guidance and counselling post</h3>
                        <p><pre>
                            Created a blogging platform with
                             features for content management, 
                            user engagement, and multimedia support. Designed with a 
                            focus on user-friendly interfaces and scalability.
                            helping the user to cope up with stress and mental strain.
                        </pre></p>
                        <a href="https://www.example.com/project3" class="btn" target="_blank">View Project</a>
                    </div>
                    <div class="portfolio-itm" id="audio">
                        
                        <img src="./IMAGE 2.jpg" class="img-responsive" id="a" alt="Image">
                        <h3>Gen z'protest</h3>
                        <i class="fa fa-audio-description" aria-hidden="false"></i>
                        <audio src="./Gen z protest feature story.mp3" controls muted></audio>
                    </div>
                    <div class="portfolio-itm" id="audio">
                        <img src="./IMAGE 2.jpg" class="img-responsive" id="a" alt="Image">
                       <h3>Radio Script</h3>
                        <i class="fa fa-audio-description" aria-hidden="false">
                            <i class="fas fa-file-audio    ">
                                <audio src="./RADIO SCRIPT_.mp3" controls></audio>
                            </i>
                        </i>
                    </div>
                </div>
            </section>
            <section id="introduction">
                <p>The environment is not just our surrounding habitat; it encompasses the entire essence of our existence. From the air we breathe and the food we eat to the water we drink, the environment is integral to our survival. An unhealthy environment poses a significant risk to our well-being as a species.</p>
            </section>
    
            <section id="climate-change">
                <h2>Climate Change</h2>
                <p>Despite its importance, the environment faces numerous threats due to human activities. One major issue is climate change, driven by greenhouse gas emissions. These gases trap heat from the sun, leading to global warming and disrupting weather patterns. Our vehicles, particularly those running on gasoline, contribute to this problem. The consequences are evident: rising sea levels threaten coastal regions, and shifting weather patterns disrupt agriculture. To mitigate these effects, we must advocate for the transition to renewable energy sources, such as wind and solar power, and work towards electrifying our vehicles while enhancing energy efficiency.</p>
            </section>
    
            <section id="global-warming">
                <h2>Global Warming</h2>
                <p>Global warming presents additional challenges, including extreme heat waves, severe droughts, and increased wildfire risks. These conditions contribute to water shortages and flooding, particularly in coastal areas. Addressing global warming requires collective efforts to reduce our carbon footprint. Simple actions, such as choosing energy-efficient appliances and conserving energy, can make a significant difference.</p>
            </section>
    
            <section id="deforestation">
                <h2>Deforestation</h2>
                <p>Deforestation is another critical issue. The clearing of forests releases carbon dioxide into the atmosphere and contributes to soil degradation, impacting food security and increasing the risk of floods. Forests also provide habitats for wildlife, and their destruction endangers animal species. Reforestation and tree planting are essential for restoring ecosystems, enhancing food supply, and reducing flood risks. Additionally, trees improve air quality, provide medicinal resources, and offer recreational opportunities.</p>
            </section>
    
            <section id="soil-erosion">
                <h2>Soil Erosion</h2>
                <p>Soil erosion, the gradual loss of the topsoil layer, is a less visible but significant problem. It results from activities like overgrazing, monocropping, farming on steep slopes, and the use of harsh pesticides and fertilizers. Protecting soil biodiversity is crucial. Measures such as planting cover crops, avoiding harmful fertilizers, managing grazing practices, and refraining from farming on steep slopes can help combat soil erosion.</p>
            </section>
    
            <section id="pollution">
                <h2>Pollution</h2>
                <p>Pollution is a pervasive threat affecting air, water, and food quality. Industrial emissions and waste disposal contaminate our air and water bodies, disrupting ecosystems and human health. To combat pollution, industries should adopt cleaner technologies, and individuals should modify their behaviors to reduce waste and pollution. Reducing noise pollution through soundproofing and limiting vehicle use can also help.</p>
            </section>
    
            <section id="biodiversity">
                <h2>Biodiversity</h2>
                <p>Biodiversity is vital for maintaining ecological stability. The loss of biodiversity threatens ecosystems and can lead to their collapse. Protecting wildlife and their habitats is essential for preserving our natural heritage and supporting tourism, which contributes to economic development.</p>
            </section>
    
            <section id="conclusion">
                <h2>Conclusion</h2>
                <p>In summary, addressing environmental issues requires responsibility and awareness of our actions. Conservation efforts are crucial for maintaining the health of our planet and its inhabitants. The environment holds a special place in my heart, and ensuring its protection remains my utmost priority. By taking collective action and making sustainable choices, we can safeguard the environment for future generations.</p>
            </section>
        </article>

        </section>

        <section id="testimonies" class="content">
            <h2>Testimonies</h2>
            <p>Need assistance or have a query? Please fill out the contact form below and I'll do my best to assist you. For updates and more content, don't forget to follow me on social media!</p>

            <div class="contact-form">
                <h2>Contact Form</h2>
                <form action="your-form-handler-url" method="post">
                    <label for="name">Name:</label>
                    <input type="text" id="name" name="name" required aria-required="true">
            
                    <label for="email">Email:</label>
                    <input type="email" id="email" name="email" required aria-required="true">
            
                    <label for="subject">Subject:</label>
                    <input type="text" id="subject" name="subject" required aria-required="true">
            
                    <label for="message">Message:</label>
                    <textarea id="message" name="message" rows="5" required aria-required="true"></textarea>
            
                    <button type="submit">Submit</button>
                </form>
            </div>
            
    
            
            <div class="social-links">
                <h2>Follow Me</h2>
                <a href="https://twitter.com/kerubon" target="_blank">Twitter</a>
                <a href="https://instagram.com/kerubon" target="_blank">Instagram</a>
            </div>
        </div>
        </section>

        <section id="blog" class="content">
            <h2>Blog</h2>
            <p>
                <!-- Add blog posts here -->
                <i class="fa fa-file-pdf-o" aria-hidden="true">
                    <i class="fa fa-file" aria-hidden="true">
                        <button src="./projects/UZIMA BOREHOLE DRILLING SYSTEM.accdb"><a href="./projects/GENEVA CONVECTION SPEECH.docx">CONVECTION</a></button>
                        <button src="./projects/UZIMA BOREHOLE DRILLING SYSTEM.accdb"><a href="./projects/ENVIRONMENT.docx">ENVIRONMENT</a></button>
                        <button src="./projects/UZIMA BOREHOLE DRILLING SYSTEM.accdb"><a href="./projects/ADVOCATING FOR BETTER CARE OF PATIENTS IN HEALTH CARE SYSTEMS.docx">ADVOCATING</a></button>
                        <button  value="project documentations" src="./projects/Human Resource.accdb">project 1</button>
                    </i>
                </i>
            </p>
            <style>
                /* Basic styling for the document */
                h1, h2, h3 {
                    font-family: Arial, sans-serif;
                }
                p {
                    font-family: Arial, sans-serif;
                    line-height: 1.6;
                }
                .section {
                    margin-bottom: 20px;
                }
                .results ul {
                    list-style-type: disc;
                    margin-left: 20px;
                }
            </style>
<section class="campaign">
    <h2>Campaign Overview</h2>
    <p>This campaign is a public communication campaign that was conducted from 15th February 2023 to 15th March 2024. The campaign aimed to advocate for improvements in patient care within healthcare systems due to increased patient frustration with these systems. Advocating for better patient care in healthcare systems is essential for improving patient outcomes, enhancing patient experiences, and ensuring equitable access to high-quality healthcare for all. The campaign's key areas included patient safety, quality of care, communication, and patient empowerment.</p>
    <p>Through collaborative efforts with healthcare providers, policymakers, and community stakeholders, a series of logistic regression models were fitted to identify factors associated with each frustration, and an ordinal regression model was fitted to identify factors associated with increasing frustrations.</p>
</section>


<section class="results">
    <h2>Results</h2>
    <p>Participants reported at least two of the six HRFs. The most commonly reported HRFs included:</p>
    <ul>
        <li>Feeling tired of describing the same condition (46%)</li>
        <li>Wishing their doctor had more time to speak with them during visits (44%)</li>
        <li>Having functional limitations (40%)</li>
        <li>Reporting more self-care barriers (40%)</li>
        <li>Visiting a physician more frequently (10%)</li>
        <li>Having less support</li>
    </ul>
    <p>These factors were associated with increasing HRFs.</p>
    <section class="introduction">
        <h2>INTRODUCTION</h2>
        <p>Patient-driven health care advocacy is often individualized and fragmented. Unlike other health care stakeholders, individual patients often don’t have the resources, influence, and networks to engage in effective, ongoing advocacy. What’s missing is a dedicated platform for patients to share their experiences and objectives.</p>
        <p>We The Patient is a campaign to empower consumers to speak for themselves about their health care experiences and their preferences for policy solutions. Consumers will have a place to share stories that describe their health care experiences, including issues related to lack of access to and cost and quality of care; medical harm; discrimination; and bureaucratic obstacles.</p>
        <p>We The Patients campaign will also empower consumers to become patient advocates, where they can take small actions to engage in policy change, such as liking or sharing a post, signing a petition, or sharing their own story, and—if they choose—take bigger steps by participating in training programs to further build their advocacy skills and engagement.</p>
        <p>Patients often experience physical and emotional issues. In the fast-paced world of modern healthcare, emotions can run high, with stress, frustration, and anger becoming palpable realities for patients. These frustrations included poor communication from and between care providers, long wait times for appointments and feedback, making decisions about care, hard-to-understand bills, out-of-pocket expenses, and managing multiple diseases.</p>
        <p>Effective communication is too often compromised in a fast-paced environment like a clinic or hospital. Patients can feel dismissed or misunderstood when their concerns are not adequately addressed. Frustration builds when there is a breakdown in the doctor-patient relationship, leading to misunderstandings and a sense of neglect.</p>
        <p>Providers must invest time in active listening, ensuring patients feel heard and valued. Transparent and empathetic communication can defuse anger, creating a more collaborative and trusting environment.</p>
        <p>Empathy requires nurses to put themselves in their patients’ shoes, demonstrate that connection, and act on that understanding to enhance care. Nurses often are the reassuring presence that makes medical treatment more bearable to patients.</p>
    </section>
    <section class="goal">
        <h2>GOAL</h2>
        <p>To improve the quality of care, service, and patient satisfaction within healthcare providers.</p>
    </section>
    
    <section class="objectives">
        <h2>OBJECTIVES</h2>
        <ol>
            <li>To foster a culture of empathy and compassion.</li>
            <li>To educate on patient empowerment and engagement.</li>
            <li>To reduce wait times and improve access to care.</li>
        </ol>
    </section>
    
    <section class="output">
        <h2>OUTPUT</h2>
        <ol>
            <li>
                <strong>1.1</strong> Provide empathy training for healthcare staff to enhance patient-provider interactions, resulting in an increase in patients reporting feeling supported and cared for within one year.
            </li>
            <li>
                <strong>1.2</strong> Implement initiatives to promote cultural competence among healthcare providers, leading to an increase in satisfaction among diverse patient populations.
            </li>
            <li>
                <strong>2.1</strong> Provide training sessions and resources to healthcare staff on effective communication techniques.
            </li>
            <li>
                <strong>2.2</strong> Establish feedback mechanisms for patients to provide input on communication experiences and identify areas for improvement.
            </li>
            <li>
                <strong>3.1</strong> Streamline appointment scheduling processes to reduce wait times for patients seeking medical care.
            </li>
            <li>
                <strong>3.2</strong> Increase availability of telemedicine services to improve access to care for patients, particularly those in remote areas.
            </li>
        </ol>
    </section>
    
    <section class="outcomes">
        <h2>OUTCOMES</h2>
        <ul>
            <li>Improved communication between healthcare providers and patients, resulting in clearer information sharing, better understanding of treatment plans, and increased patient engagement in their care.</li>
            <li>Greater levels of patient empowerment and self-efficacy, demonstrated by patients taking a more active role in their healthcare decisions, advocating for their needs, and participating in shared decision-making processes.</li>
            <li>Progress towards reducing healthcare disparities and improving access to care for underserved and marginalized populations, leading to more equitable healthcare.</li>
        </ul>
    </section>
    <section class="theoretical-approaches">
        <h2>THEORETICAL APPROACHES</h2>
    
        <article class="theory-of-planned-behavior">
            <h3>THEORY OF PLANNED BEHAVIOR</h3>
            <p>The Theory of Planned Behavior uses a person’s personal attitude and opinion in combination with their perceived control of the behavior and societal subjective norms to influence their behavioral intention, which will lead to the behavior or action.</p>
            <p>It explains human behavior in three constructs.</p>
            <figure>
                <img src="path/to/theory-of-planned-behavior-figure.jpg" alt="Theory of Planned Behavior">
                <figcaption>Fig 3. Theory of Planned Behaviour</figcaption>
            </figure>
    
            <h4>Attitudes</h4>
            <p>Refers to an individual’s evaluation of performing a behavior. In this campaign for better patient care, the campaign can work to shape positive attitudes among healthcare providers, patients, and stakeholders towards practices that prioritize patient-centered care, effective communication, and safety. Strategies may include providing education on the benefits of patient-centered care and highlighting the importance of empathetic and respectful interactions between healthcare providers and patients.</p>
    
            <h4>Subjective Norms</h4>
            <p>Represents the perceived social pressure or influence to perform or not to perform a behavior. In the campaign, efforts can be made to influence subjective norms by highlighting societal expectations and norms around patient care, promoting role models who embody desired care practices, and leveraging social networks and peer support to reinforce positive behaviors.</p>
    
            <h4>Perceived Behavioral Control</h4>
            <p>Refers to an individual’s belief in their ability to perform a behavior and the perceived ease or difficulty of doing so. The campaign can address perceived behavioral control by providing resources, training, and support to healthcare providers to improve their skills and confidence in delivering quality patient care.</p>
        </article>
    
        <article class="social-cognitive-theory">
            <h3>SOCIAL COGNITIVE THEORY</h3>
            <p>This theory describes the influence of individual experiences, the actions of others, and environmental factors on individual health behaviors.</p>
            <p>Key components of the Social Cognitive Theory related to individual behavior will include:</p>
            <figure>
                <img src="path/to/social-cognitive-theory-figure.jpg" alt="Social Cognitive Theory">
                <figcaption>Fig 4. Social Cognitive Theory</figcaption>
            </figure>
    
            <h4>Self-Efficacy</h4>
            <p>The campaign can enhance healthcare providers’ self-efficacy by providing training, resources, and support to develop the necessary skills and confidence to deliver better care. Highlighting success stories and positive outcomes resulting from improved care practices can boost providers’ confidence in their ability to make a difference.</p>
    
            <h4>Reinforcement</h4>
            <p>The campaign can advocate for changes at the organizational level to support better care practices, such as implementing patient-centered policies, providing adequate staffing and resources, and creating a culture of safety and continuous improvement.</p>
    
            <h4>Behavioral Activity</h4>
            <p>The campaign can utilize role models such as healthcare providers who exemplify patient-centered care, effective communication, and safety practices. By showcasing these models through testimonials, videos, and case studies, the campaign can inspire others to adopt similar behaviors and practices.</p>
    
            <h4>Observational Learning</h4>
            <p>The campaign can provide opportunities for healthcare providers to observe and learn from peers who demonstrate exemplary patient care practices. This could involve learning initiatives or educational workshops where best practices are demonstrated and discussed.</p>
        </article>
    
        <article class="theory-of-reasoned-action">
            <h3>THE THEORY OF REASONED ACTION</h3>
            <p>Suggests that behavioral intentions are determined by an individual’s attitudes toward the behavior and subjective norms regarding the behavior. Here’s how the Theory of Reasoned Action can support a campaign for better care of patients in healthcare systems.</p>
        </article>
    </section>
    <section class="behavioral-intentions">
        <h2>Behavioral Intentions</h2>
        <p>The campaign can increase healthcare providers’ intentions to engage in better care practices. Strong intentions are more likely to translate into actual behavior change, leading to improved care for patients in healthcare systems.</p>
    
        <h3>Campaign Strategies</h3>
        <p>This may involve educational campaigns, training programs, and communication strategies aimed at shaping positive attitudes towards patient-centered care, safety practices, and effective communication.</p>
    
        <h3>Subjective Norms</h3>
        <p>The campaign can work to establish subjective norms supportive of better care practices by highlighting societal expectations and norms regarding patient care, promoting role models with desired care behaviors, and leveraging social networks and peer support to reinforce positive behaviors.</p>
    
        <h3>Attitudes Towards Behavior</h3>
        <p>The campaign can work to shape positive attitudes among healthcare providers toward practices that prioritize patient-centered care, effective communication, and safety.</p>
    </section>
    
    <section class="time-frame-approaches">
        <h2>TIME FRAME AND APPROACHES</h2>
    
        <article class="preliminary">
            <h3>PRELIMINARY</h3>
            <p>We conducted a thorough review of existing literature related to patient care, healthcare quality, patient satisfaction, relevant healthcare policies, and regulations. This helped in understanding the current state of patient care, identifying challenges, and exploring potential areas of improvement.</p>
            <p>We later conducted interviews and focus group discussions with various stakeholders, including patients, healthcare providers, administrators, and advocacy groups. This helped in gaining diverse perspectives on patient care issues, understanding factors contributing to challenges, and identifying potential solutions.</p>
        </article>
    
        <article class="findings">
            <h3>FINDINGS</h3>
            <p>We reviewed patients’ feedback, satisfaction surveys, and complaints data from healthcare facilities to identify common issues and concerns raised by patients regarding their care experiences. This provided valuable insights into specific areas that need improvement, such as communication with healthcare providers, wait times, or access to services.</p>
        </article>
    
        <article class="planning">
            <h3>PLANNING</h3>
            <p>This phase took place from 15th April to 1st July. The information gathered from our research findings proved to be helpful as it enabled us to develop a proper campaign message focusing on advocating for improvements in communication, accessibility, and quality of care. We also developed effective campaign channels to ensure that all messages were communicated clearly to our target audiences. The campaign budget was also developed.</p>
        </article>
    
        <article class="campaign-awareness">
            <h3>CAMPAIGN AWARENESS</h3>
            <p>This took place from 1st August to 1st October. We partnered with local communities, schools, and organizations to raise awareness about patient care issues and promote health literacy. We organized community events, health fairs, and outreach programs to connect with underserved populations and address their healthcare needs.</p>
        </article>
    </section>
    
    <section class="implementation-stage">
        <h2>IMPLEMENTATION STAGE</h2>
        <p>This took place from 2nd October to 1st December. We developed a detailed timeline and budget for the campaign activities, including outreach efforts, educational programs, and advocacy initiatives. We utilized communication channels to disseminate campaign messages and engaged with the target audience.</p>
        <p>We monitored and evaluated the effectiveness of the campaign activities through feedback mechanisms, surveys, and data analysis, making adjustments as needed to achieve campaign objectives.</p>
    </section>
    
    <section class="summative-evaluation">
        <h2>SUMMATIVE EVALUATION</h2>
        <p>This took place from 5th December to 20th December. We conducted a regular assessment to measure the impact of the campaign on raising awareness, changing attitudes, and improving patient outcomes.</p>
        <p>We collected feedback from stakeholders, including patients, healthcare providers, and policymakers, to gauge the effectiveness of campaign strategies and identify areas for improvement.</p>
    
        <h3>Objectives and Criteria:</h3>
        <ul>
            <li>Increase awareness about patient-centered care practices.</li>
            <li>Advocate for policy changes to prioritize patient needs and improve healthcare delivery.</li>
            <li>Empower patients to actively participate in their own care decisions and advocate for their rights.</li>
            <li>Influence healthcare providers to adopt patient-centered care practices and improve communication with patients.</li>
        </ul>
    
        <h3>Data Collection Methods:</h3>
        <ul>
            <li><strong>Surveys:</strong> We conducted surveys among campaign participants, healthcare providers, and patients to assess changes in awareness, attitudes, and behaviors related to patient-centered care.</li>
            <li><strong>Interviews:</strong> We conducted interviews with key stakeholders, including policymakers, healthcare administrators, and advocacy group leaders, to gather insights into the impact of the campaign on policy changes and organizational practices.</li>
            <li><strong>Document Review:</strong> We reviewed campaign materials, media coverage, and policy documents to assess the reach and influence of the campaign.</li>
            <li><strong>Quantitative Data Analysis:</strong> We analyzed quantitative data, such as survey responses and campaign metrics, to measure changes in awareness, advocacy actions taken, and policy outcomes.</li>
        </ul>
    
        <h3>Outcome Assessment:</h3>
        <ul>
            <li><strong>Increased Awareness:</strong> There was an increase in awareness levels about patient-centered care practices among healthcare providers, patients, and the community.</li>
            <li><strong>Policy Impact:</strong> The campaign influenced policy changes and initiatives aimed at improving patient care standards and regulations.</li>
            <li><strong>Patient Empowerment:</strong> The campaign impacted patients' knowledge, confidence, and ability to advocate for their rights and participate in their own care decisions.</li>
            <li><strong>Healthcare Provider Engagement:</strong> There was a positive change in the level of engagement and adoption of patient-centered care practices among healthcare providers, including changes in communication with patients and involvement in advocacy efforts.</li>
        </ul>
    
        <h3>Comparison and Benchmarking:</h3>
        <p>We compared campaign outcomes to pre-established benchmarks and targets set at the beginning of the campaign.</p>
    
        <h3>Feedback and Recommendations:</h3>
        <p>Feedback on the strengths and weaknesses of the campaign was based on evaluation findings. We identified areas for improvement and made recommendations for future advocacy efforts, including strategies for sustaining momentum and expanding impact.</p>
    
        <h3>Reporting and Communication:</h3>
        <p>We prepared a comprehensive report summarizing the evaluation findings, conclusions, and recommendations. Results were communicated to campaign stakeholders, including funders, decision-makers, healthcare providers, patients, and advocacy groups.</p>
    
        <h3>Use of Findings:</h3>
        <p>We used the evaluation findings to inform decision-making, advocacy strategies, and future campaign planning. The results were shared with stakeholders to demonstrate the impact of the campaign and advocate for continued support for patient-centered care initiatives.</p>
    </section>
    
    <section class="timeline-of-events">
        <h2>TIMELINE OF EVENTS</h2>
        <figure>
            <img src="path/to/timeline-of-events.jpg" alt="Timeline of Events">
            <figcaption>Table 1. Timeline of Events</figcaption>
        </figure>
    </section>
    <section class="timeline-of-events">
        <h2>Table 1. Timeline of Events</h2>
        <table>
            <thead>
                <tr>
                    <th>ACTIVITY</th>
                    <th>March 2023</th>
                    <th>April 2023</th>
                    <th>August 2023</th>
                    <th>October 2023</th>
                    <th>December 2023</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Preliminaries</td>
                    <td>X</td>
                    <td>X</td>
                    <td></td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>Campaign Awareness</td>
                    <td></td>
                    <td>X</td>
                    <td>X</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>Campaign Implementation</td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td>X</td>
                    <td></td>
                </tr>
                <tr>
                    <td>Outcome Evaluation</td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td>X</td>
                </tr>
            </tbody>
        </table>
    </section>
    
    <section class="target-audience">
        <h2>TARGET AUDIENCE</h2>
    
        <h3>Primary Target Audience</h3>
        <ul>
            <li><strong>Healthcare Providers:</strong> This group includes doctors, nurses, physician assistants, and allied health professionals who directly interact with patients and play a crucial role in delivering care. They are the primary targets for education and training on patient-centered care practices, communication skills, and empathy towards patients.</li>
            <li><strong>Patients and Caregivers:</strong> Patients and their caregivers are at the center of the campaign's efforts to improve patient care. They are targeted to empower them to be active participants in their own care decisions, advocate for their rights, and demand high-quality care from healthcare providers.</li>
        </ul>
    
        <h3>Secondary Target Audience</h3>
        <ul>
            <li><strong>Community Leaders and Advocacy Groups:</strong> These groups are secondary targets for collaboration and support in advancing the campaign's goals. They help amplify the campaign's message, mobilize community resources, and advocate for policy changes.</li>
            <li><strong>Educational Institutions and Professional Associations:</strong> Medical schools, nursing programs, and professional associations representing healthcare providers are secondary targets for promoting education and training on patient-centered care practices. They incorporate campaign materials and resources into their curriculum and continuing education programs to reach future healthcare professionals.</li>
            <li><strong>Media and Public Opinion Influencers:</strong> Journalists, bloggers, and social media influencers are secondary targets for raising awareness and generating public support for the campaign. They help amplify campaign messages, share patient stories, and highlight the importance of improving patient care in healthcare systems.</li>
        </ul>
    </section>
    
    <section class="message-strategy-design">
        <h2>MESSAGE STRATEGY DESIGN</h2>
        <ul>
            <li><strong>Empathy Heals:</strong> Communicates the idea that showing empathy, understanding, and compassion towards others can have a healing effect.</li>
            <li><strong>Voice for Care:</strong> Emphasizes the role of advocacy in ensuring that patients receive compassionate, respectful, and effective care.</li>
            <li><strong>Quality Care Starts with You:</strong> By encouraging individuals to speak up, this message emphasizes the importance of self-advocacy and active participation in one's own healthcare.</li>
            <li><strong>Together Let's Redefine Healthcare:</strong> Implies that change is needed and achievable, but requires the collective effort of all stakeholders – patients, healthcare providers, policymakers, and the community.</li>
            <li><strong>Afya Ni Haki:</strong> Asserts that everyone should have the right to quality healthcare services that meet their needs, promote well-being, and enable them to live healthy and fulfilling lives.</li>
        </ul>
    </section>
    
    <section class="message-confirmation-table">
        <h2>Table 2. Message Confirmation Table</h2>
        <table>
            <thead>
                <tr>
                    <th>MESSAGE</th>
                    <th>AUDIENCE</th>
                    <th>CHANNEL</th>
                    <th>INFORMATION DELIVERED</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Empathy Heals</td>
                    <td>Primary</td>
                    <td>Education Workshops, Newspapers</td>
                    <td>Communicates the idea that showing empathy, understanding, and compassion towards others can have a healing effect.</td>
                </tr>
                <tr>
                    <td>Voice for Care</td>
                    <td>Primary</td>
                    <td>Social Media Platforms, Education Workshops, Radio</td>
                    <td>Emphasizes the role of advocacy in ensuring that patients receive compassionate, respectful, and effective care.</td>
                </tr>
                <tr>
                    <td>Quality Care Starts with You</td>
                    <td>Secondary</td>
                    <td>Roadshows, Posters</td>
                    <td>The message emphasizes the importance of self-advocacy and active participation in one's own healthcare.</td>
                </tr>
                <tr>
                    <td>Together Let's Redefine Healthcare</td>
                    <td>Secondary</td>
                    <td>Television, Radio</td>
                    <td>This message implies that change is needed and achievable, but requires the collective effort of all stakeholders – patients, healthcare providers, policymakers, and the community.</td>
                </tr>
                <tr>
                    <td>Afya Ni Haki</td>
                    <td>Secondary</td>
                    <td>Storytelling, Newspapers, Community Events</td>
                    <td>Asserts that everyone should have the right to quality healthcare services that meet their needs, promote well-being, and enable them to live healthy and fulfilling lives.</td>
                </tr>
            </tbody>
        </table>
    </section>
    
    <section class="campaign-appeals">
        <h2>CAMPAIGN APPEALS</h2>
        <ul>
            <li><strong>Emotional Appeal:</strong> Appeals to emotions such as empathy, compassion, fear, or hope to evoke a strong emotional response and motivate action. For example, using heartwarming stories of individuals who have benefited from the campaign's cause to elicit empathy and support.</li>
            <li><strong>Social Appeal:</strong> Appeals to social norms, values, and identity to foster a sense of belonging and social responsibility. This involved highlighting the collective impact of individual actions, emphasizing social approval or disapproval, and leveraging social influence to encourage behavior change.</li>
            <li><strong>Rational Appeal:</strong> Appeals to logic, reason, and evidence to persuade the audience of the campaign's message. This included presenting facts, statistics, and logical arguments to demonstrate the need for action and the effectiveness of proposed solutions.</li>
            <li><strong>Statistical Appeal:</strong> Presented data on healthcare utilization rates and disparities in treatment outcomes to illustrate the need for improved care for underserved communities.</li>
            <li><strong>Pain Appeal:</strong> Shared stories of patients who have experienced medical bankruptcy and faced insurmountable medical bills due to lack of insurance coverage or high out-of-pocket costs.</li>
        </ul>
    </section>
    
    <section class="campaign-strategies-techniques">
        <h2>CAMPAIGN STRATEGIES AND TECHNIQUES</h2>
        <ul>
            <li><strong>Education and Awareness Campaigns:</strong> To raise awareness about the importance of patient-centered care, healthcare rights, and the impact of quality care on patient outcomes. Utilize various channels such as social media, educational workshops, community events, and informational materials to disseminate information and engage the public.</li>
            <li><strong>Storytelling:</strong> Share compelling stories and testimonials from patients and caregivers to humanize the campaign and illustrate the impact of quality care on people's lives.</li>
            <li><strong>Media Engagement:</strong> Utilize traditional media outlets, such as newspapers, television, and radio, as well as digital platforms, including social media and blogs, to disseminate campaign messages and raise awareness.</li>
            <li><strong>Posters:</strong> Create visually appealing posters with bold colors, engaging graphics, and clear messaging to capture attention and convey the campaign's message effectively. Use imagery and design elements that resonate with the target audience and evoke emotions.</li>
            <li><strong>Roadshows:</strong> Organize roadshows in various communities to directly engage with people and raise awareness about the campaign. Choose locations with high foot traffic or areas where the target audience is likely to be present.</li>
            <li><strong>Data Collection and Research:</strong> Collect data and conduct research to identify gaps in patient care, measure outcomes, and inform evidence-based practices. Use data to track progress, evaluate the impact of interventions, and advocate for policy changes that improve patient outcomes.</li>
        </ul>
    </section>
    
    <section class="media-plan">
        <h2>Table 3. Media Plan Table</h2>
        <table>
            <thead>
                <tr>
                    <th>Media Channels</th>
                    <th>Budgeted Activity</th>
                    <th>Cost (Ksh)</th>
                    <th>Time Frame</th>
                    <th>Impact</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Social Media</td>
                    <td>Facebook, Twitter, Instagram, Websites, Blogs, Text messages</td>
                    <td>70,000</td>
                    <td>2 months</td>
                    <td>70% of the general population reached</td>
                </tr>
                <tr>
                    <td>Television and Radio Adverts</td>
                    <td>Commercial Adverts</td>
                    <td>140,000</td>
                    <td>5 months</td>
                    <td>65% of the general population educated</td>
                </tr>
                <tr>
                    <td>Billboards</td>
                    <td>Engaging in advertisement agencies</td>
                    <td>60,000</td>
                    <td>3 months</td>
                    <td>50% of the general population informed</td>
                </tr>
                <tr>
                    <td>Print Advert</td>
                    <td>Posters, Newspapers</td>
                    <td>50,000</td>
                    <td>1 month</td>
                    <td>80% of the general population raised awareness</td>
                </tr>
            </tbody>
            <tfoot>
                <tr>
                    <td colspan="2">TOTAL</td>
                    <td>320,000</td>
                    <td></td>
                    <td></td>
                </tr>
            </tfoot>
        </table>
    </section>
    
    <section class="overall-campaign-budget">
        <h2>Table 4. Campaign Budget Table</h2>
        <table>
            <thead>
                <tr>
                    <th>Task</th>
                    <th>Item</th>
                    <th>Total Amount (Ksh)</th>
                    <th>Time</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Research</td>
                    <td>Research materials, Transport, Personnel, Print Papers</td>
                    <td>150,000, 20,000, 50,000, 10,000</td>
                    <td>4 months</td>
                </tr>
                <tr>
                    <td>Media Plan</td>
                    <td>Broadcast media, Social Media, Print media</td>
                    <td>350,000, 150,000, 100,000</td>
                    <td>2 months</td>
                </tr>
                <tr>
                    <td>Public Reference</td>
                    <td>Workshops, Events</td>
                    <td>50,000, 45,000</td>
                    <td>3 months</td>
                </tr>
                <tr>
                    <td>Post Research</td>
                    <td>Evaluation materials, Transport</td>
                    <td>50,000, 8,000</td>
                    <td>2 months</td>
                </tr>
            </tbody>
            <tfoot>
                <tr>
                    <td colspan="2">GRAND TOTAL</td>
                    <td>983,000</td>
                    <td></td>
                </tr>
            </tfoot>
        </table>
    </section>
    
    <section class="campaign-evaluation">
        <h2>CAMPAIGN EVALUATION</h2>
        <h3>Formative Evaluation</h3>
        <p>Conducted interviews and focus groups with campaign participants, stakeholders, and key informants to gather in-depth insights and perspectives on the campaign's impact and effectiveness.</p>
    
        <h3>Process Evaluation</h3>
        <p>Assessed the implementation of the campaign activities, including the delivery of interventions, utilization of resources, and adherence to timelines and protocols. Evaluated the reach, coverage, and fidelity of campaign activities to ensure they were carried out as planned.</p>
    
        <h3>Outcome Evaluation</h3>
        <p>Measured the short-term, intermediate, and long-term outcomes of the campaign in terms of changes in knowledge, attitudes, behaviors, and health outcomes among the target audience. Used quantitative and qualitative methods to assess the impact of the campaign on its intended outcomes.</p>
    
        <h3>Impact Evaluation</h3>
        <p>Evaluated the broader societal and systemic impact of the campaign, including positive changes in policies, practices, and norms related to patient care and healthcare delivery. Assessed the sustainability of the campaign's impact over time and found that it had a greater long-term contribution to addressing underlying issues and root causes.</p>
    </section>
    
    <section class="challenges">
        <h2>CHALLENGES</h2>
        <ul>
            <li><strong>Resource Constraints:</strong> Faced with limited resources, including funding, manpower, and organizational support, which constrained the ability to effectively raise awareness and drive change.</li>
            <li><strong>Complexity of Issues:</strong> Patient care issues are often multifaceted and complex, involving various stakeholders, policies, and systemic factors that required careful navigation and strategic advocacy approaches.</li>
            <li><strong>Lack of Awareness:</strong> Many people were not fully aware of the issues surrounding patient care, including rights, responsibilities, and quality standards.</li>
            <li><strong>Resistance to Change:</strong> Some areas of healthcare systems and providers resisted implementing changes to improve patient care due to inertia, perceived costs, and skepticism about the effectiveness of proposed interventions.</li>
            <li><strong>Fragmentation of Healthcare:</strong> Fragmentation within healthcare systems, including siloed services and disjointed communication between providers, hindered efforts to deliver holistic and coordinated care to patients.</li>
        </ul>
    </section>
    <section class="conclusion">
        <h2>CONCLUSION</h2>
        <p>In conclusion, our campaign advocating for better patient care has been a journey fueled by passion, commitment, and the shared belief that every individual deserves access to high-quality healthcare. Throughout this endeavor, we have strived to amplify the voices of patients, caregivers, and healthcare providers, advocating for reforms that prioritize patient well-being and dignity.</p>
        <p>As we reflect on the impact of our campaign, we take pride in the progress we have achieved:</p>
        <ul>
            <li><strong>Increased Awareness:</strong> Through innovative messaging, community engagement, and media outreach, we have succeeded in raising awareness about the importance of patient-centered care and the need for systemic improvements in healthcare systems.</li>
        </ul>
        <p>As we bid farewell to this campaign, we express our deepest gratitude to all those who have supported and contributed to our efforts. Together, we have made a tangible difference in the lives of countless individuals, and we remain steadfast in our pursuit of a healthcare system that prioritizes the needs and well-being of every patient.</p>
    </section>
    
    <section class="recommendation">
        <h2>RECOMMENDATION</h2>
        <p>It's crucial to provide actionable recommendations to ensure continued progress in enhancing healthcare systems and patient experiences. Here are some recommendations:</p>
        <ul>
            <li><strong>Policy Advocacy:</strong> Advocate for the adoption and implementation of patient-centered policies at local, regional, and national levels. This includes advocating for policies that prioritize patient safety, improve healthcare quality, and promote transparency in healthcare delivery.</li>
            <li><strong>Education and Awareness:</strong> Develop educational programs and resources to increase awareness among patients, caregivers, and healthcare providers about patient rights, available resources, and strategies for navigating the healthcare system. This can empower individuals to become more informed and engaged in their own care.</li>
            <li><strong>Community Engagement:</strong> Foster partnerships with community organizations, advocacy groups, and healthcare institutions to engage diverse stakeholders in conversations about patient care. By involving communities in the design and implementation of healthcare initiatives, we can ensure that solutions are culturally responsive and meet the unique needs of different populations.</li>
            <li><strong>Continued Monitoring and Evaluation:</strong> Establish mechanisms for ongoing monitoring and evaluation to assess the impact of advocacy efforts and identify opportunities for refinement. By regularly evaluating campaign strategies and outcomes, we can adapt our approach to maximize effectiveness and address emerging challenges.</li>
        </ul>
    </section>
    
    <section class="references">
        <h2>REFERENCE</h2>
        <ol>
            <li>Philip J, Kissane DW. Responding to difficult emotions. In: Kissane DW, Bultz B, Butow P, et al.. Handbook of Communication in Oncology and Palliative Care. New York, Oxford University Press, 2010; pp. 135–146. [Google Scholar]</li>
            <li>Jackson JL, Kroenke K. Difficult patient encounters in the ambulatory clinic: clinical predictors and outcomes. Arch Intern Med 1999; 159: 1069–1075. [PubMed] [Google Scholar]</li>
            <li>Kreger J. When your patients are in mourning. FPM. 2003; 10: 49–50. [PubMed] [Google Scholar]</li>
            <li>Epstein RM. Mindful Practice. JAMA 1999; 282: 833–839. [PubMed] [Google Scholar]</li>
            <li>Edmondson AC. Learning from failure in health care: frequent opportunities, pervasive barriers. Qual Safety Health Care 2004; 13: Suppl. 2, ii3–ii9. [PMC free article] [PubMed] [Google Scholar]</li>
            <li>Bramson RM. Coping with difficult people. Garden City, Anchor Press/Doubleday, 1981. [Google Scholar]</li>
            <li>European Respiratory Society. E-Learning resources: How to communicate effectively with patients. www.ers-education.org/events/courses/how-to-communicate-effectively-with-patients.aspx Date last accessed: March 23, 2017.</li>
            <li>Impact of the COVID-19 pandemic on cancer care in OECD countries, OECD Health Working Paper No. 141, May 2022.</li>
            <li>The economics of patient safety Part IV: Safety in the workplace - Occupational safety as the bedrock of resilient health systems, OECD Health Working Paper No. 130, September 2021.</li>
            <li>Chapter 11 the Leading Edge: The Role of Governance, Leadership, and Culture in Improving Patient Safety, in the Overlooked Pandemic - How to Transform Patient Safety and Save Healthcare Systems, the G20 Health and Development Partnership (G20HDP) and RLDatix, March 2021.</li>
            <li>The Economics of Patient Safety: From analysis to action, October 2020.</li>
            <li>The economics of patient safety Part III: Long-term care - Valuing safety for the long haul, OECD Health Working Paper No. 121, September 2020.</li>
            <li>System governance towards improved patient safety, OECD Health Working Paper No. 120, September 2020.</li>
            <li>Culture as a cure: Assessments of patient safety culture in OECD countries, OECD Health Working Paper No. 119, June 2020.</li>
            <li>Is Cardiovascular Disease Slowing Improvements in Life Expectancy? OECD and The King's Fund Workshop Proceedings, May 2020.</li>
            <li>Methodological development of international measurement of acute myocardial infarction 30-day mortality rates at the hospital level, OECD Health Working Paper No. 114, December 2019.</li>
            <li>Improving Healthcare Quality in Europe: Characteristics, effectiveness and implementation of different strategies, September 2019. This volume is the result of a collaboration between the European Observatory on Health Systems and Policies and the OECD Health Division.</li>
            <li>Delivering Quality Health Services: A Global Imperative, July 2018.</li>
            <li>Also read the related BMJ Opinion piece: Universal quality healthcare coverage - a commitment to building a healthier and more productive society, July 2018.</li>
            <li>Measuring Patient Safety - Opening the Black Box, Policy Brief prepared for the 3rd Global Ministerial Summit on Patient Safety in Tokyo, April 2018.</li>
            <li>Bandura, Albert (1976). Social Cognitive Theory. Englewood Cliffs, NJ: Prentice Hall. ISBN 978-0138167448.</li>
        </ol>
    </section>
                        
</section>

<section class="conclusion">
        </section>

        <section id="services" class="content">
            <h2>Services</h2>
            <p>
                <!-- Add services here -->
               <pre>

                
               </pre>
            </p>
        </section>

        <section id="education" class="content">
            <h2>Education</h2>
            <p>I have a diverse educational background, which has equipped me with a broad range of skills and knowledge. Below is a summary of my academic journey:</p>
        
            <div class="ed">
                <table class="ed--tbl">
                    <thead>
                        <tr>
                            <th>Education Level</th>
                            <th>Primary</th>
                            <th>Secondary</th>
                            <th>Tertiary</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Schools Attended</td>
                            <td>Crystall Hill Academy</td>
                            <td>Moi Tea Girls</td>
                            <td>Multimedia University</td>
                        </tr>
                        <tr>
                            <td>Achievements</td>
                            <td>350 Marks</td>
                            <td>B (Plain)</td>
                            <td>Pass</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        
            <div class="university-details">
                <h3>Multimedia University of Kenya</h3>
                <p><strong>Faculty:</strong> Media and Communication</p>
                <p><strong>Degree:</strong> Bachelor in Applied Communication</p>
                <p><strong>Name:</strong> Naomi Kerubo</p>
                <p><strong>Admission Number:</strong> MCS-233-120/2022</p>
                <p><strong>Course:</strong> Public Communication Campaigns</p>
                <p><strong>Course Code:</strong> MAC 2312</p>
                <p><strong>Date:</strong> April 24, 2023</p>
            </div>
        </section>
        
    </main>

    <footer>
        <p>&copy; 2024 Kerubo personal website. All rights reserved.</p>
    </footer>

    <script src="./index.js"></script>
</body>
</html>
