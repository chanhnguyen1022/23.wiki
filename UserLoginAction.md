/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/16.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package fjs.cs.action;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.*;

import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;

import fjs.cs.action.form.UserLoginForm;
import fjs.cs.dao.UserLoginDAO;

public class UserLoginAction extends Action {
	/**
	 * Method contain action of form login.
	 */
	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response)
			throws Exception {
		UserLoginForm loginForm = (UserLoginForm) form;
		String username = loginForm.getUserId();
		String password = loginForm.getPassword();
		UserLoginDAO dao = new UserLoginDAO();
		/**
		 * Get the return value of the authenticate function in the UserLoginDAO
		 * class to perform the mapping
		 */
		if (dao.authenticate(username, password)) {
			/**
			 * if result is true mapping success if result is false mapping
			 * failure
			 */
			return mapping.findForward("success");
		}
		return mapping.findForward("failure");
	}
}