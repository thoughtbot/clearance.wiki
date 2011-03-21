In your model:

    class User < ActiveRecord::Base
      include Clearance::User
       
      def email_optional?
        true
      end
      
      def authenticate(username, password)
        return nil  unless user = find_by_username(username)
        return user if     user.authenticated?(password)
      end
    end

In app/controllers/sessions_controller.rb:

    class SessionsController < Clearance::SessionsController
      def create
        @user = ::User.authenticate(params[:session][:username],
                                    params[:session][:password])
        if @user.nil?
          flash_failure_after_create
          render :template => 'sessions/new', :status => :unauthorized
        else
          sign_in(@user)
          flash_success_after_create
          redirect_back_or(url_after_create)
        end
      end
    end

In config/routes.rb:

    resource :session, :only => [:create]
    match 'sign_in' => 'sessions#create', :via => :post, :as => 'sign_in'
