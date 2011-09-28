Ultra-hackey Rake task to dump a Graphviz file for all active record models that have a workflow


    namespace :workflow do
        desc "Create graphviz for models that define Workflow"
        task :graphs => :environment do
          klasses = []
          Dir["#{Rails.root}/app/models/*"].each do |file|
            model = File.basename(file, ".*").classify
            next if model.nil?
            begin
              # puts "Found AR Model #{model}"
              klass = model.constantize
            rescue NameError
              puts "Looks like #{model} is not an Active Record model, skipping"
            end
            klasses << klass if klass && klass.included_modules.include?(Workflow)
          end
          klass_names = klasses.map(&:to_s).join("\n")
          puts "Found workflow models: #{klass_names}"
          puts
      
          klasses.each do |klass|
            puts "Workflow for #{klass}"
            filename = "#{Rails.root}/tmp/#{klass.to_s.tableize}_workflow.dot"
            File.open("#{filename}",'w') do |f|
              f.write "digraph G {\n"
              # f.write "  node [style=filled,color=white,shape=record];\n"
              f.write "  label=\"#{klass.to_s.tableize.humanize.titleize}\";"
              klass.workflow_spec.states.values.each do |s|
                f.write "  #{s.to_s.titleize};" + "\n"
              end

              klass.workflow_spec.states.values.each do |s|
                s.events.each_pair do |n,e|
                  f.write "  #{s.to_s.titleize} -> #{e.transitions_to.to_s.titleize} [label=\"#{e.name.to_s.titleize}\"];" + "\n"
                end
              end
          
              f.write "}"
            end
            sh %{open #{Rails.root}/tmp}
          end
       end
    end
