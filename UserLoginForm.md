/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/16.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package fjs.cs.action.form;

import javax.servlet.http.HttpServletRequest;

import org.apache.struts.action.ActionErrors;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionMapping;
import org.apache.struts.action.ActionMessage;

public class UserLoginForm extends ActionForm {
	/**
	 * Form contain value input to user. Store data for processing, handle
	 * validation errors and send data to Action for processing
	 */
	private static final long serialVersionUID = 1L;
	private String userId;
	private String password;

	/**
	 * Check value input, If the username is empty, an error message is
	 * displayed.
	 * */
	public ActionErrors validate(ActionMapping mapping,
			HttpServletRequest request) {
		ActionErrors errors = new ActionErrors();
		if (userId == null || userId.length() < 1) {
			errors.add("userId", new ActionMessage("error.userId.required"));
			/**
			 * Check value input, If the password is empty, an error message is
			 * displayed.
			 * */
		}
		if (password == null || password.length() < 1) {
			errors.add("password", new ActionMessage("error.password.required"));
		}
		/** 
		 * Return messenger error dislay in creen.
		*/
		return errors;
	}

	public UserLoginForm() {
	}

	public String getUserId() {
		return userId;
	}

	public void setUserId(String userId) {
		this.userId = userId;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

}